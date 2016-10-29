### SignalR Log Hub
The assembly for signalr has been left out. However, if you look in Admin/Views/Dashboard/Index.cshtml, notice the getScript flow there.

    $.getScript("/signalr/hubs", function () {
        // subscribing to hub:logs
        var hub = $.connection.logs;
        $.connection.hub.logging = true;
        // receiver end for logs newentry
        hub.client.processEntry = function (s, mainTableOnly) {
            var values = $(s).get(0);
            console.log(values);
            var _keys = ["Date", "Thread", "Level", "Logger", "Message", "Exception"];
            var szHtml = "<tr>";
            $(_keys).each(function () {
                szHtml += logEntryCellHtml(this, values);
            });
            szHtml += '</tr>';
            $(szHtml).insertBefore($('#logMessages tr:first-child'))

            if ($('#logMessages')[0].children.length > 250)
                $('#logMessages tr:last-child').remove();

            if (mainTableOnly)
                return;

            _keys = ["Date", "Level", "Message", "Exception"];
            szHtml = "<tr>";
            $(_keys).each(function () {
                szHtml += logEntryCellHtml(this, values);
            });
            szHtml += '</tr>';

            $(szHtml).insertBefore($('#logStream tr:first-child'))

            if ($('#logMessages')[0].children.length > 15)
                $('#logMessages tr:last-child').remove();

        }
        $.connection.hub.start().done(function () {

            hub.server.getLogs(50).then(function (list) {
                for (var i = list.length - 1; i >= 0; i--) {
                    hub.client.processEntry($([list[i]]), i > list.length - 20);
                }
            })
        })
    });

_hub.server.getLogs_ would pick up X log entries and put em in a the tables.
 
_hub.client.processEntry_ would be enabling server to push logs out to clients, connected to it - i'll show a quickie SignalR 2.0 Hub for this purpose here

    public static class UserHandler
    {
        public static HashSet<string> ConnectedIds = new HashSet<string>();
    }

    public class Queue
    {
        private readonly ILog log = LogManager.GetLogger(System.Reflection.MethodBase.GetCurrentMethod().DeclaringType);
        // lazy initialized static instance
        private readonly static Lazy<Queue> _instance
            = new Lazy<Queue>(() => new Queue(GlobalHost.ConnectionManager.GetHubContext<Logs>().Clients));

        // and its getter
        public static Queue Instance
        {
            get
            {
                return _instance.Value;
            }
        }
        // placeholder timer (private singleton = no gc)
        private readonly Timer _timer;

        // placeholder queue for log messages
        private readonly List<LogEntityModel> _messages = new List<LogEntityModel>();

        private ClinicDb _logDb;
        private DateTime _lastPushMessageTimeStamp = DateTime.Now;

        // Autowiring Clients from hub context
        private IHubConnectionContext<dynamic> Clients { get; set; }
        private Queue(IHubConnectionContext<dynamic> clients)
        {
            this.Clients = clients;
            this._logDb = new ClinicDb();

            this._messages.Clear();
            this._timer = new Timer(Run, null, 2500, 1500);
        }
        private void Run(object state)
        {
            try
            {
                IQueryable set = _logDb.Log
                    .Where(e => e.Date > _lastPushMessageTimeStamp)
                    .OrderByDescending(e => e.Date)
                    .Take(10);
                foreach (LogEntityModel entry in set)
                {
                    Clients.All.processEntry(entry);
                    if (entry.Date > _lastPushMessageTimeStamp) _lastPushMessageTimeStamp = entry.Date;
                }
            }
            catch (Exception e)
            {
                log.Error(e);
            }
        }

    }


    [Authorize]
    [HubName("logs")]
    public class Logs : Hub
    {
        private readonly ILog log = LogManager.GetLogger(System.Reflection.MethodBase.GetCurrentMethod().DeclaringType);

        private readonly Queue _queue;
        public Logs() : this(Queue.Instance) { }

        public Logs(Queue queue)
        {
            _queue = queue;
        }

        public void Broadcast(LogEntityModel entry)
        {
            Clients.All.onNewLogEntry(entry);
        }
        public List<LogEntityModel> getLogsPaged(int count, int offset)
        {
            try { 
            using (var db = new ClinicDb())
            {
                if (offset > 0)
                    return db.Log.OrderByDescending(e => e.Date).Skip(count * offset).Take(count).ToList();
                else return db.Log.OrderByDescending(e => e.Date).Take(count).ToList();
            }
            } catch(Exception e)
            {
                log.Error(e);
                return new List<LogEntityModel>();
            }
        }
        public List<LogEntityModel> getLogs(int count)
        {
            try { 
            using (var db = new ClinicDb())
            {
                return db.Log.OrderByDescending(e => e.Date).Take(count).ToList();
            }
            }
            catch (Exception e)
            {
                log.Error(e);
                return new List<LogEntityModel>();
            }
        }
        //
        // Summary:
        //     Called when the connection connects to this hub instance.
        //
        // Returns:
        //     A System.Threading.Tasks.Task
        public override Task OnConnected()
        {
            log.Debug("User connected to Logs hub (" + Context.ConnectionId + ")");
            UserHandler.ConnectedIds.Add(Context.ConnectionId);
            return base.OnReconnected();
        }
        //
        // Summary:
        //     Called when a connection disconnects from this hub gracefully or due to a timeout.
        //
        // Parameters:
        //   stopCalled:
        //     true, if stop was called on the client closing the connection gracefully; false,
        //     if the connection has been lost for longer than the Microsoft.AspNet.SignalR.Configuration.IConfigurationManager.DisconnectTimeout.
        //     Timeouts can be caused by clients reconnecting to another SignalR server in scaleout.
        //
        // Returns:
        //     A System.Threading.Tasks.Task
        public override Task OnDisconnected(bool stopCalled)
        {
            log.Debug("User disconnected from Logs hub (" + Context.ConnectionId + ")");
            UserHandler.ConnectedIds.Remove(Context.ConnectionId);
            return base.OnDisconnected(stopCalled);
        }
        //
        // Summary:
        //     Called when the connection reconnects to this hub instance.
        //
        // Returns:
        //     A System.Threading.Tasks.Task
        public override Task OnReconnected()
        {
            log.Debug("User reconnected to Logs hub (" + Context.ConnectionId + ")");
            UserHandler.ConnectedIds.Add(Context.ConnectionId);
            return base.OnReconnected();
        }
    }
