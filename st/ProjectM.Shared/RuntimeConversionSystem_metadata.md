Type: ProjectM.RuntimeConversionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.RuntimeConversionSystem/<>c__DisplayClass7_0

	Field: _BlobAssetStore
		Type: Unity.Entities.BlobAssetStore
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ConversionWorld
		Type: Unity.Entities.World
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _RuntimeSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.ServerRuntimeSettings>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _SingletonEntityQuery_WorldTypeSingleton_0
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _SingletonEntityQuery_ServerRuntimeSettings_1
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01215790
		Ram Offset 0x181216390
		Virtual Method Slot: 5

	Method: CreateConversionWorld:
		Accessibility: Private
		Return Type: Unity.Entities.World
		File Offset 0x012155E0
		Ram Offset 0x1812161e0
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 13

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01215880
		Ram Offset 0x181216480
		Virtual Method Slot: 9

	Method: Convert:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x01215040
		Ram Offset 0x181215c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: runPostProcessingAndMoveEntities
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: silentConversion
			Type: System.Boolean
			Default Value: 
	Method: CopyConvertedPrefabsAndPostProcess:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x012152F0
		Ram Offset 0x181215ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabConversionWorld
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: simulatedLoadToWorld
			Type: System.Nullable`1<ProjectM.LoadToTargetWorld>
			Default Value: 
	Method: RunPostProcessingInConversionWorldAndMoveEntities:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x01215960
		Ram Offset 0x181216560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conversionWorld
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: optionalResultEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: useSimulatedLoadToWorld
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: simulatedLoadToWorld
			Type: ProjectM.LoadToTargetWorld
			Default Value: 
	Method: UpdateConvertOnDemandLogs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01215680
		Ram Offset 0x181216280
		Virtual Method Slot: 4
