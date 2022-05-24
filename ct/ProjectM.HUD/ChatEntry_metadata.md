Type: ProjectM.UI.ChatEntry:
	Base Class: 
		System.Object

	Interfaces:

	Field: Timestamp
		Type: System.Int64
		Offset in Defining Type: 0x10
		Has Default: False

	Field: MessageType
		Type: ProjectM.Network.ServerChatMessageType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: From
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: FromType
		Type: ProjectM.UI.MessageFromType
		Offset in Defining Type: 0x24
		Has Default: False

	Field: MessageText
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: FullText
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
