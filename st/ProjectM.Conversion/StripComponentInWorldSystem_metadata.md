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
		File Offset 0x01BE49C0
		Ram Offset 0x181be55c0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BE5270
		Ram Offset 0x181be5e70
		Virtual Method Slot: 9

	Method: DestroyBecauseOfStaticBaked:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01BE31F0
		Ram Offset 0x181be3df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentsInArchetype
			Type: System.Collections.Generic.List`1<Unity.Entities.ComponentType>
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BE52D0
		Ram Offset 0x181be5ed0
		Virtual Method Slot: 13

	Method: GetComponentsToStrip:
		Accessibility: Private
		Return Type: System.Collections.Generic.HashSet`1<System.Int32>
		File Offset 0x01BE4120
		Ram Offset 0x181be4d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldType
			Type: ProjectM.WorldType
			Default Value: 
	Method: AddComponentTypesWithAttribute:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BE2F30
		Ram Offset 0x181be3b30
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
		File Offset 0x01BE3480
		Ram Offset 0x181be4080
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
		File Offset 0x01BE47F0
		Ram Offset 0x181be53f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01BE4910
		Ram Offset 0x181be5510
		Virtual Method Slot: 4
