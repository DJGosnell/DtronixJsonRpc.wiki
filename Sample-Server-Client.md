### Simple JsonRpcClient/Server

### Example
```csharp
class YourActionHandler : ActionHandler<YourActionHandler> {
	private YourActions _YourActions = null;
	public YourActions YourActions {
		get { return _YourActions ?? (_YourActions = new YourActions(Connector)); }
	}

	public override string Version { get; } = "1.0";
}

class YourActions : JsonRpcActions<YourActionHandler> {
	public YourActions(JsonRpcClient<YourActionHandler> connector, [CallerMemberName] string member_name = "") : base(connector, member_name) { }

	public class NotifyClientServerArgs {
		public string Message { get; set; }
	}

	[ActionMethod(JsonRpcSource.Client)]
	public void NotifyClient(NotifyClientServerArgs args, string id = null) {
		if (Notify(args, ref id)) {
			// Code to call on the Client.
		}
	}

	[ActionMethod(JsonRpcSource.Server)]
	public void NotifyServer(bool complete, string id = null) {
		if (Notify(complete, ref id)) {
			// Code to call on the Server.
		}
	}

	[ActionMethod(JsonRpcSource.Server)]
	public async Task<int> ServerIncrement(int number, string id = null) {
		if (RequestResult(number, ref id)) {
			return await Connector.WaitForResult<int>(id);
		}

		// Code to call on the Server.
		return ++number;
	}
}

class Program {
	static void Main() {
		var server = new JsonRpcServer<YourActionHandler>();
		var client = JsonRpcClient<YourActionHandler>.CreateClient("localhost");
		server.OnStart += async (sender, e) => {
			Task.Run(() => client.Connect());

			// Calls the server action and can not receive a response.
			client.Actions.YourActions.NotifyServer(true);

			// Will wait for the server response.
			var new_number = await client.Actions.YourActions.ServerIncrement(5);
		};

		Task.Run(() => server.Start());

		Console.ReadLine();
	}
}
```