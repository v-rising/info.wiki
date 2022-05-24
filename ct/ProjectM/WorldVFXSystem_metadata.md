Type: ProjectM.WorldVFXSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _SnowVFX
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _RainVFX
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _DustVFX
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _StartVaultVFX
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _FarbaneVFX
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _DunleyVFX
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _CursedForestVFX
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SilverlightHillsVFX
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _SnowEffect
		Type: UnityEngine.VFX.VisualEffect
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _RainEffect
		Type: UnityEngine.VFX.VisualEffect
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _DustEffect
		Type: UnityEngine.VFX.VisualEffect
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _StartVaultEffect
		Type: UnityEngine.VFX.VisualEffect
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _FarbaneEffect
		Type: UnityEngine.VFX.VisualEffect
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _DunleyEffect
		Type: UnityEngine.VFX.VisualEffect
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _CursedForestEffect
		Type: UnityEngine.VFX.VisualEffect
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _SilverlightHillsEffect
		Type: UnityEngine.VFX.VisualEffect
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _SnowSpawnRateProp
		Type: UnityEngine.VFX.Utility.ExposedProperty
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _RainSpawnRateProp
		Type: UnityEngine.VFX.Utility.ExposedProperty
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _DustSpawnRateProp
		Type: UnityEngine.VFX.Utility.ExposedProperty
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _StartVaultSpawnRateProp
		Type: UnityEngine.VFX.Utility.ExposedProperty
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _FarbaneSpawnRateProp
		Type: UnityEngine.VFX.Utility.ExposedProperty
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _DunleySpawnRateProp
		Type: UnityEngine.VFX.Utility.ExposedProperty
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _CursedForestSpawnRateProp
		Type: UnityEngine.VFX.Utility.ExposedProperty
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _SilverlightHillsSpawnRateProp
		Type: UnityEngine.VFX.Utility.ExposedProperty
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _SnowMinMaxSpawnRate
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _RainMinMaxSpawnRate
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _DustMinMaxSpawnRate
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _StartVaultMinMaxSpawnRate
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: _FarbaneMinMaxSpawnRate
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _DunleyMinMaxSpawnRate
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _CursedForestMinMaxSpawnRate
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _SilverlightHillsMinMaxSpawnRate
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _CallbackNeedsCleanup
		Type: System.Boolean
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _SingletonEntityQuery_HybridCameraData_36
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x120
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02729260
		Ram Offset 0x18272a460
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027292A0
		Ram Offset 0x18272a4a0
		Virtual Method Slot: 9

	Method: OnVolumeStackUpdateWorldVFX:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0272A050
		Ram Offset 0x18272b250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volumeStack
			Type: UnityEngine.Rendering.VolumeStack
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027293C0
		Ram Offset 0x18272a5c0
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
		File Offset 0x027291B0
		Ram Offset 0x18272a3b0
		Virtual Method Slot: 4
