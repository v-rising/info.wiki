Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDefInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ParamName
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ParamType
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_ParamName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x025BBF30
		Ram Offset 0x1825bd130
		Virtual Method Slot: 65535

	Method: set_ParamName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BBFA0
		Ram Offset 0x1825bd1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ParamType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType
		File Offset 0x00CEA270
		Ram Offset 0x180ceb470
		Virtual Method Slot: 65535

	Method: set_ParamType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E129A0
		Ram Offset 0x180e13ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BBE20
		Ram Offset 0x1825bd020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDef
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BBEA0
		Ram Offset 0x1825bd0a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BBDC0
		Ram Offset 0x1825bcfc0
		Virtual Method Slot: 5
