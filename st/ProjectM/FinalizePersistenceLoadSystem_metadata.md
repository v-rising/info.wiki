Type: ProjectM.FinalizePersistenceLoadSystem:
	Base Class: 
		Unity.Entities.ComponentSystemGroup

	Interfaces:

	Nested Types:
		ProjectM.FinalizePersistenceLoadSystem/KeepDataAfterPersistenceTestSingleton
		ProjectM.FinalizePersistenceLoadSystem/LoadedFromPersistenceTag

	Field: _LoadedTagQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _PersistenceDebuggingSingleton
		Type: SingletonAccessor`1<ProjectM.PersistenceDebuggingEnabled>
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048F7D10
		Ram Offset 0x1848f8910
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048F7EA0
		Ram Offset 0x1848f8aa0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048F7EE0
		Ram Offset 0x1848f8ae0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F8120
		Ram Offset 0x1848f8d20
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
