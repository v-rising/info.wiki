Type: ProjectM.Shared.Systems.ClientPerformanceChatSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Static Field: TIME_BETWEEN_ANNOUNCEMENTS
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5400

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NextMessageTime
		Type: System.Double
		Offset in Defining Type: 0x20
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023EF4E0
		Ram Offset 0x1823f06e0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023EF570
		Ram Offset 0x1823f0770
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
