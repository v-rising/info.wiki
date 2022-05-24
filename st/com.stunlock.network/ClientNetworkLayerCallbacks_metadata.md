Type: Stunlock.Network.ClientNetworkLayerCallbacks:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: OnDataReceived
		Type: Stunlock.Network.ClientDataReceivedDelegate
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OnClientConnected
		Type: Stunlock.Network.ClientConnectedDelegate
		Offset in Defining Type: 0x8
		Has Default: False

	Field: OnClientDisconnected
		Type: Stunlock.Network.ClientDisconnectedDelegate
		Offset in Defining Type: 0x10
		Has Default: False

	Field: OnLoadingDataReceived
		Type: Stunlock.Network.ClientLoadingDataDelegate
		Offset in Defining Type: 0x18
		Has Default: False
