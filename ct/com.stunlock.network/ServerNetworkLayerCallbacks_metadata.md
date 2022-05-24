Type: Stunlock.Network.ServerNetworkLayerCallbacks:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: OnDataReceived
		Type: Stunlock.Network.ServerDataReceivedDelegate
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OnConnectionApproval
		Type: Stunlock.Network.ServerConnectionApproval
		Offset in Defining Type: 0x8
		Has Default: False

	Field: OnUserConnected
		Type: Stunlock.Network.ServerUserConnectedDelegate
		Offset in Defining Type: 0x10
		Has Default: False

	Field: OnUserDisconnected
		Type: Stunlock.Network.ServerUserDisconnectedDelegate
		Offset in Defining Type: 0x18
		Has Default: False
