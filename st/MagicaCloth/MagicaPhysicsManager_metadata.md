Type: MagicaCloth.MagicaPhysicsManager:
	Base Class: 
		MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>

	Interfaces:

	Nested Types:
		MagicaCloth.MagicaPhysicsManager/<>c
		MagicaCloth.MagicaPhysicsManager/<>c__DisplayClass64_0

	Field: updateTime
		Type: MagicaCloth.UpdateTimeManager
		Offset in Defining Type: 0x18
		Has Default: False

	Field: particle
		Type: MagicaCloth.PhysicsManagerParticleData
		Offset in Defining Type: 0x20
		Has Default: False

	Field: bone
		Type: MagicaCloth.PhysicsManagerBoneData
		Offset in Defining Type: 0x28
		Has Default: False

	Field: mesh
		Type: MagicaCloth.PhysicsManagerMeshData
		Offset in Defining Type: 0x30
		Has Default: False

	Field: team
		Type: MagicaCloth.PhysicsManagerTeamData
		Offset in Defining Type: 0x38
		Has Default: False

	Field: wind
		Type: MagicaCloth.PhysicsManagerWindData
		Offset in Defining Type: 0x40
		Has Default: False

	Field: component
		Type: MagicaCloth.PhysicsManagerComponent
		Offset in Defining Type: 0x48
		Has Default: False

	Field: compute
		Type: MagicaCloth.PhysicsManagerCompute
		Offset in Defining Type: 0x50
		Has Default: False

	Field: OnPreUpdate
		Type: MagicaCloth.PhysicsManagerPreUpdateEvent
		Offset in Defining Type: 0x58
		Has Default: False

	Field: OnPostUpdate
		Type: MagicaCloth.PhysicsManagerPostUpdateEvent
		Offset in Defining Type: 0x60
		Has Default: False

	Field: useDelay
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: updatePlayerLoop
		Type: System.Boolean
		Offset in Defining Type: 0x69
		Has Default: False

	Field: isActive
		Type: System.Boolean
		Offset in Defining Type: 0x6A
		Has Default: False

	Method: get_UpdatePerSeccond:
		Accessibility: Public
		Return Type: MagicaCloth.UpdateTimeManager/UpdateCount
		File Offset 0x021F1F20
		Ram Offset 0x1821f2b20
		Virtual Method Slot: 65535

	Method: set_UpdatePerSeccond:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F1F90
		Ram Offset 0x1821f2b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.UpdateTimeManager/UpdateCount
			Default Value: 
	Method: get_UpdateMode:
		Accessibility: Public
		Return Type: MagicaCloth.UpdateTimeManager/UpdateMode
		File Offset 0x021F1F00
		Ram Offset 0x1821f2b00
		Virtual Method Slot: 65535

	Method: set_UpdateMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F1F70
		Ram Offset 0x1821f2b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.UpdateTimeManager/UpdateMode
			Default Value: 
	Method: SetGlobalTimeScale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F1A30
		Ram Offset 0x1821f2630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeScale
			Type: System.Single
			Default Value: 
	Method: GetGlobalTimeScale:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x021F0F00
		Ram Offset 0x1821f1b00
		Virtual Method Slot: 65535

	Method: get_FuturePredictionRate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x021F1E20
		Ram Offset 0x1821f2a20
		Virtual Method Slot: 65535

	Method: set_FuturePredictionRate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F1F40
		Ram Offset 0x1821f2b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_UpdateTime:
		Accessibility: Public
		Return Type: MagicaCloth.UpdateTimeManager
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: get_Particle:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsManagerParticleData
		File Offset 0x021F1E80
		Ram Offset 0x1821f2a80
		Virtual Method Slot: 65535

	Method: get_Bone:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsManagerBoneData
		File Offset 0x021F1D60
		Ram Offset 0x1821f2960
		Virtual Method Slot: 65535

	Method: get_Mesh:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsManagerMeshData
		File Offset 0x021F1E40
		Ram Offset 0x1821f2a40
		Virtual Method Slot: 65535

	Method: get_Team:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsManagerTeamData
		File Offset 0x021F1EC0
		Ram Offset 0x1821f2ac0
		Virtual Method Slot: 65535

	Method: get_Wind:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsManagerWindData
		File Offset 0x01FAD390
		Ram Offset 0x181fadf90
		Virtual Method Slot: 65535

	Method: get_Component:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsManagerComponent
		File Offset 0x021F1DA0
		Ram Offset 0x1821f29a0
		Virtual Method Slot: 65535

	Method: get_Compute:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsManagerCompute
		File Offset 0x021F1DE0
		Ram Offset 0x1821f29e0
		Virtual Method Slot: 65535

	Method: get_IsDelay:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x019E3650
		Ram Offset 0x1819e4250
		Virtual Method Slot: 65535

	Method: get_IsActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x019E3680
		Ram Offset 0x1819e4280
		Virtual Method Slot: 65535

	Method: set_IsActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F1F60
		Ram Offset 0x1821f2b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Awake:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021F0630
		Ram Offset 0x1821f1230
		Virtual Method Slot: 4

	Method: InitSingleton:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021F0FA0
		Ram Offset 0x1821f1ba0
		Virtual Method Slot: 7

	Method: DuplicateDetection:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021F0C60
		Ram Offset 0x1821f1860
		Virtual Method Slot: 6

		Parameter 0:
			Name: duplicate
			Type: MagicaCloth.MagicaPhysicsManager
			Default Value: 
	Method: OnEnable:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021F1370
		Ram Offset 0x1821f1f70
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021F1320
		Ram Offset 0x1821f1f20
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021F1A70
		Ram Offset 0x1821f2670
		Virtual Method Slot: 65535

	Method: FixedUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021F0ED0
		Ram Offset 0x1821f1ad0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021F1160
		Ram Offset 0x1821f1d60
		Virtual Method Slot: 5

	Method: AfterEarlyUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021F00A0
		Ram Offset 0x1821f0ca0
		Virtual Method Slot: 65535

	Method: AfterFixedUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021F00E0
		Ram Offset 0x1821f0ce0
		Virtual Method Slot: 65535

	Method: AfterUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021F0530
		Ram Offset 0x1821f1130
		Virtual Method Slot: 65535

	Method: AfterLateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021F01E0
		Ram Offset 0x1821f0de0
		Virtual Method Slot: 65535

	Method: PostLateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021F13C0
		Ram Offset 0x1821f1fc0
		Virtual Method Slot: 65535

	Method: AfterRendering:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021F0470
		Ram Offset 0x1821f1070
		Virtual Method Slot: 65535

	Method: BeginUpdate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F0670
		Ram Offset 0x1821f1270
		Virtual Method Slot: 65535

	Method: EndUpdate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F0CD0
		Ram Offset 0x1821f18d0
		Virtual Method Slot: 65535

	Method: Init:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021F1130
		Ram Offset 0x1821f1d30
		Virtual Method Slot: 65535

	Method: InitCustomGameLoop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F0F20
		Ram Offset 0x1821f1b20
		Virtual Method Slot: 65535

	Method: SetCustomGameLoop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F1540
		Ram Offset 0x1821f2140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: playerLoop
			Type: UnityEngine.LowLevel.PlayerLoopSystem
			Default Value: 
	Method: CheckRegist:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x021F0A70
		Ram Offset 0x1821f1670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: playerLoop
			Type: UnityEngine.LowLevel.PlayerLoopSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F1B00
		Ram Offset 0x1821f2700
		Virtual Method Slot: 65535
