Type: ProjectM.ServerDebugLogs:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Field: LogCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: WarningCount
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ErrorCount
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ExceptionCount
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02096320
		Ram Offset 0x182096f20
		Virtual Method Slot: 65535

	Method: GetData:
		Accessibility: Public
		Return Type: ProjectM.ServerDebugLogs
		File Offset 0x048C64D0
		Ram Offset 0x1848c70d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 