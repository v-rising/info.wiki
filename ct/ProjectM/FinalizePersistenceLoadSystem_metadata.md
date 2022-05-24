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
		File Offset 0x02260E30
		Ram Offset 0x182262030
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02260FC0
		Ram Offset 0x1822621c0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02261000
		Ram Offset 0x182262200
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02261240
		Ram Offset 0x182262440
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
