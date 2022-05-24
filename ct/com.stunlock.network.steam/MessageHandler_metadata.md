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
		File Offset 0x05D75910
		Ram Offset 0x185d76b10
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
		File Offset 0x05D75030
		Ram Offset 0x185d76230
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
		File Offset 0x05D74D00
		Ram Offset 0x185d75f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: Stunlock.Network.Steam.Wrapper.NetMessage
			Default Value: 
	Method: ReturnToCache:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D752A0
		Ram Offset 0x185d764a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: messageData
			Type: Stunlock.Network.Steam.Wrapper.ByteArray
			Default Value: 
	Method: GetByteArray:
		Accessibility: Private
		Return Type: Stunlock.Network.Steam.Wrapper.ByteArray
		File Offset 0x05D74B20
		Ram Offset 0x185d75d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: requiredSize
			Type: System.Int32
			Default Value: 
	Method: SendMessage:
		Accessibility: Public
		Return Type: Steamworks.EResult
		File Offset 0x05D75300
		Ram Offset 0x185d76500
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
		File Offset 0x05D74DC0
		Ram Offset 0x185d75fc0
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
		File Offset 0x05D75570
		Ram Offset 0x185d76770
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
		File Offset 0x05D74930
		Ram Offset 0x185d75b30
		Virtual Method Slot: 4

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D75820
		Ram Offset 0x185d76a20
		Virtual Method Slot: 65535
