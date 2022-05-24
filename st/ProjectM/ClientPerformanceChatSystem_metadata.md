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
		File Offset 0x049BEE50
		Ram Offset 0x1849bfa50
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049BEEE0
		Ram Offset 0x1849bfae0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
