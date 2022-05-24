Type: ProjectM.Shared.Systems.StripComponentInWorldSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Shared.Systems.StripComponentInWorldSystem/DestroyArchetype
		ProjectM.Shared.Systems.StripComponentInWorldSystem/StripComponentTypeCache
		ProjectM.Shared.Systems.StripComponentInWorldSystem/TypeWithInfo
		ProjectM.Shared.Systems.StripComponentInWorldSystem/ArchetypeInfo
		ProjectM.Shared.Systems.StripComponentInWorldSystem/<>c

	Field: _StaticBakedDestroyComponents
		Type: System.Collections.Generic.HashSet`1<System.Int32>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ComponentReuse
		Type: System.Collections.Generic.List`1<Unity.Entities.ComponentType>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ArchetypeMapping
		Type: System.Collections.Generic.Dictionary`2<Unity.Entities.EntityArchetype,Unity.Entities.EntityArchetype>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _StaticComponentTypeIndex
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ArchetypesToDestroyQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _HybridChunkInfoQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ChunkWorldRenderBoundsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _SingletonEntityQuery_LoadToTargetWorld_2
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036B2660
		Ram Offset 0x1836b3860
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036B2F10
		Ram Offset 0x1836b4110
		Virtual Method Slot: 9

	Method: DestroyBecauseOfStaticBaked:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x036B0E90
		Ram Offset 0x1836b2090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentsInArchetype
			Type: System.Collections.Generic.List`1<Unity.Entities.ComponentType>
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036B2F70
		Ram Offset 0x1836b4170
		Virtual Method Slot: 13

	Method: GetComponentsToStrip:
		Accessibility: Private
		Return Type: System.Collections.Generic.HashSet`1<System.Int32>
		File Offset 0x036B1DC0
		Ram Offset 0x1836b2fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldType
			Type: ProjectM.WorldType
			Default Value: 
	Method: AddComponentTypesWithAttribute:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x036B0BD0
		Ram Offset 0x1836b1dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentsToStrip
			Type: System.Collections.Generic.HashSet`1<System.Int32>
			Default Value: 
		Parameter 1:
			Name: worldType
			Type: ProjectM.WorldType
			Default Value: 
	Method: DumpArchetypeInformation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x036B1120
		Ram Offset 0x1836b2320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: description
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: numToPrint
			Type: System.Int32
			Default Value: 0
		Parameter 3:
			Name: fullInfo
			Type: System.Boolean
			Default Value: False
	Method: GetDumpFilePath:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x036B2490
		Ram Offset 0x1836b3690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x036B25B0
		Ram Offset 0x1836b37b0
		Virtual Method Slot: 4
