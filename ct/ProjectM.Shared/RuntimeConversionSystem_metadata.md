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
		File Offset 0x02BDF0D0
		Ram Offset 0x182be02d0
		Virtual Method Slot: 5

	Method: CreateConversionWorld:
		Accessibility: Private
		Return Type: Unity.Entities.World
		File Offset 0x02BDEF20
		Ram Offset 0x182be0120
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 13

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BDF1C0
		Ram Offset 0x182be03c0
		Virtual Method Slot: 9

	Method: Convert:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BDE980
		Ram Offset 0x182bdfb80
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
		File Offset 0x02BDEC30
		Ram Offset 0x182bdfe30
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
		File Offset 0x02BDF2A0
		Ram Offset 0x182be04a0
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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02BDEFC0
		Ram Offset 0x182be01c0
		Virtual Method Slot: 4
