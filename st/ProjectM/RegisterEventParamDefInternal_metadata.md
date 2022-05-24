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
		File Offset 0x049FF9D0
		Ram Offset 0x184a005d0
		Virtual Method Slot: 65535

	Method: set_ParamName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FFA40
		Ram Offset 0x184a00640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ParamType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType
		File Offset 0x00DBAF20
		Ram Offset 0x180dbbb20
		Virtual Method Slot: 65535

	Method: set_ParamType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0236B8A0
		Ram Offset 0x18236c4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FF8C0
		Ram Offset 0x184a004c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDef
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FF940
		Ram Offset 0x184a00540
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FF860
		Ram Offset 0x184a00460
		Virtual Method Slot: 5
