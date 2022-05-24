Type: ProjectM.UI.ChatMessageLine:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:

	Field: ChatLine
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _LastText
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _T
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Set:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x010F3D00
		Ram Offset 0x1810f4900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: messageType
			Type: ProjectM.Network.ServerChatMessageType
			Default Value: 
		Parameter 2:
			Name: fromType
			Type: ProjectM.UI.MessageFromType
			Default Value: 
		Parameter 3:
			Name: colors
			Type: ProjectM.UI.ChatColorsAsset
			Default Value: 
		Parameter 4:
			Name: fontSize
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: focused
			Type: System.Boolean
			Default Value: False
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
