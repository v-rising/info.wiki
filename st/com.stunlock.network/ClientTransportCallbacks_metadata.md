Type: Stunlock.Network.ClientTransportCallbacks:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: OnDataReceived
		Type: Stunlock.Network.ClientTransportDataReceivedDelegate
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OnConnect
		Type: Stunlock.Network.ClientTransportConnectedDelegate
		Offset in Defining Type: 0x8
		Has Default: False

	Field: OnDisconnect
		Type: Stunlock.Network.ClientTransportDisconnectedDelegate
		Offset in Defining Type: 0x10
		Has Default: False
