Type: ProjectM.DayTimeSpanSettings:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: Days
		Type: ProjectM.TimeSpanWeekDayFlag
		Offset in Defining Type: 0x18
		Has Default: False

	Field: StartMonth
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: EndMonth
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: StartHour
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: StartMinute
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: EndHour
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: EndMinute
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_PrefabGuid:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x013CFC20
		Ram Offset 0x1813d0820
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: ProjectM.DayTimeSpan
		File Offset 0x013CFB90
		Ram Offset 0x1813d0790
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013CF990
		Ram Offset 0x1813d0590
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013CFBF0
		Ram Offset 0x1813d07f0
		Virtual Method Slot: 65535
