Type: Stunlock.Network.Steam.Wrapper.MessageHandler:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Static Field: _NewMessageCallback
		Type: Stunlock.Network.Steam.Wrapper.Native/NewMessageCallbackDelegate
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _SingleNewMessageCallback
		Type: Stunlock.Network.Steam.Wrapper.Native/NewMessageCallbackDelegate
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _FreeByteArrays
		Type: System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.ByteArray>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _NewMessages
		Type: System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.NetMessage>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _IsForServerSocket
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _NewMessage
		Type: System.Nullable`1<Stunlock.Network.Steam.Wrapper.NetMessage>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _BufferSize
		Type: System.Int32
		Offset in Defining Type: 0x68
		Has Default: False

	Static Field: _CurrentlyPollingMessageHandler
		Type: Stunlock.Network.Steam.Wrapper.MessageHandler
		Offset in Defining Type: 0xFFFFFFFF80000000
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446C300
		Ram Offset 0x18446cf00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: isForServerSocket
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: messageBufferAmount
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: bufferSize
			Type: System.Int32
			Default Value: 
	Method: ReadMessagesOnConnection:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0446BA20
		Ram Offset 0x18446c620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionID
			Type: Steamworks.HSteamNetConnection
			Default Value: 
		Parameter 1:
			Name: maxMessagesRead
			Type: System.Int32
			Default Value: 10
	Method: GetNextMessage:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0446B6F0
		Ram Offset 0x18446c2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: Stunlock.Network.Steam.Wrapper.NetMessage
			Default Value: 
	Method: ReturnToCache:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446BC90
		Ram Offset 0x18446c890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: messageData
			Type: Stunlock.Network.Steam.Wrapper.ByteArray
			Default Value: 
	Method: GetByteArray:
		Accessibility: Private
		Return Type: Stunlock.Network.Steam.Wrapper.ByteArray
		File Offset 0x0446B510
		Ram Offset 0x18446c110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: requiredSize
			Type: System.Int32
			Default Value: 
	Method: SendMessage:
		Accessibility: Public
		Return Type: Steamworks.EResult
		File Offset 0x0446BCF0
		Ram Offset 0x18446c8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetConnection
			Type: Steamworks.HSteamNetConnection
			Default Value: 
		Parameter 1:
			Name: byteArray
			Type: Stunlock.Network.Steam.Wrapper.ByteArray
			Default Value: 
		Parameter 2:
			Name: byteCount
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: reliable
			Type: System.Boolean
			Default Value: 
	Method: NewMessage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0446B7B0
		Ram Offset 0x18446c3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: messageInfo
			Type: Stunlock.Network.Steam.Wrapper.SteamMessageInfo
			Default Value: 
		Parameter 1:
			Name: dataArrayPtr
			Type: System.IntPtr
			Default Value: 
	Method: SingleNewMessage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0446BF60
		Ram Offset 0x18446cb60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: messageInfo
			Type: Stunlock.Network.Steam.Wrapper.SteamMessageInfo
			Default Value: 
		Parameter 1:
			Name: dataArrayPtr
			Type: System.IntPtr
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446B320
		Ram Offset 0x18446bf20
		Virtual Method Slot: 4

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0446C210
		Ram Offset 0x18446ce10
		Virtual Method Slot: 65535
