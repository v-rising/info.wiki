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
		File Offset 0x0131E630
		Ram Offset 0x18131f830
		Virtual Method Slot: 65535

	Method: set_UpdatePerSeccond:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D3B750
		Ram Offset 0x183d3c950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.UpdateTimeManager/UpdateCount
			Default Value: 
	Method: get_UpdateMode:
		Accessibility: Public
		Return Type: MagicaCloth.UpdateTimeManager/UpdateMode
		File Offset 0x03D3B6E0
		Ram Offset 0x183d3c8e0
		Virtual Method Slot: 65535

	Method: set_UpdateMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D3B730
		Ram Offset 0x183d3c930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.UpdateTimeManager/UpdateMode
			Default Value: 
	Method: SetGlobalTimeScale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D3B210
		Ram Offset 0x183d3c410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeScale
			Type: System.Single
			Default Value: 
	Method: GetGlobalTimeScale:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03D3A6E0
		Ram Offset 0x183d3b8e0
		Virtual Method Slot: 65535

	Method: get_FuturePredictionRate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03D3B600
		Ram Offset 0x183d3c800
		Virtual Method Slot: 65535

	Method: set_FuturePredictionRate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D3B700
		Ram Offset 0x183d3c900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_UpdateTime:
		Accessibility: Public
		Return Type: MagicaCloth.UpdateTimeManager
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: get_Particle:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsManagerParticleData
		File Offset 0x03D3B660
		Ram Offset 0x183d3c860
		Virtual Method Slot: 65535

	Method: get_Bone:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsManagerBoneData
		File Offset 0x03D3B540
		Ram Offset 0x183d3c740
		Virtual Method Slot: 65535

	Method: get_Mesh:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsManagerMeshData
		File Offset 0x03D3B620
		Ram Offset 0x183d3c820
		Virtual Method Slot: 65535

	Method: get_Team:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsManagerTeamData
		File Offset 0x03D3B6A0
		Ram Offset 0x183d3c8a0
		Virtual Method Slot: 65535

	Method: get_Wind:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsManagerWindData
		File Offset 0x03B19BE0
		Ram Offset 0x183b1ade0
		Virtual Method Slot: 65535

	Method: get_Component:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsManagerComponent
		File Offset 0x03D3B580
		Ram Offset 0x183d3c780
		Virtual Method Slot: 65535

	Method: get_Compute:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsManagerCompute
		File Offset 0x03D3B5C0
		Ram Offset 0x183d3c7c0
		Virtual Method Slot: 65535

	Method: get_IsDelay:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C76AA0
		Ram Offset 0x180c77ca0
		Virtual Method Slot: 65535

	Method: get_IsActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C76B00
		Ram Offset 0x180c77d00
		Virtual Method Slot: 65535

	Method: set_IsActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D3B720
		Ram Offset 0x183d3c920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Awake:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D39E10
		Ram Offset 0x183d3b010
		Virtual Method Slot: 4

	Method: InitSingleton:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D3A780
		Ram Offset 0x183d3b980
		Virtual Method Slot: 7

	Method: DuplicateDetection:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D3A440
		Ram Offset 0x183d3b640
		Virtual Method Slot: 6

		Parameter 0:
			Name: duplicate
			Type: MagicaCloth.MagicaPhysicsManager
			Default Value: 
	Method: OnEnable:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D3AB50
		Ram Offset 0x183d3bd50
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D3AB00
		Ram Offset 0x183d3bd00
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03D3B250
		Ram Offset 0x183d3c450
		Virtual Method Slot: 65535

	Method: FixedUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03D3A6B0
		Ram Offset 0x183d3b8b0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D3A940
		Ram Offset 0x183d3bb40
		Virtual Method Slot: 5

	Method: AfterEarlyUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03D39880
		Ram Offset 0x183d3aa80
		Virtual Method Slot: 65535

	Method: AfterFixedUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03D398C0
		Ram Offset 0x183d3aac0
		Virtual Method Slot: 65535

	Method: AfterUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03D39D10
		Ram Offset 0x183d3af10
		Virtual Method Slot: 65535

	Method: AfterLateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03D399C0
		Ram Offset 0x183d3abc0
		Virtual Method Slot: 65535

	Method: PostLateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03D3ABA0
		Ram Offset 0x183d3bda0
		Virtual Method Slot: 65535

	Method: AfterRendering:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03D39C50
		Ram Offset 0x183d3ae50
		Virtual Method Slot: 65535

	Method: BeginUpdate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D39E50
		Ram Offset 0x183d3b050
		Virtual Method Slot: 65535

	Method: EndUpdate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D3A4B0
		Ram Offset 0x183d3b6b0
		Virtual Method Slot: 65535

	Method: Init:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03D3A910
		Ram Offset 0x183d3bb10
		Virtual Method Slot: 65535

	Method: InitCustomGameLoop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D3A700
		Ram Offset 0x183d3b900
		Virtual Method Slot: 65535

	Method: SetCustomGameLoop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D3AD20
		Ram Offset 0x183d3bf20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: playerLoop
			Type: UnityEngine.LowLevel.PlayerLoopSystem
			Default Value: 
	Method: CheckRegist:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03D3A250
		Ram Offset 0x183d3b450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: playerLoop
			Type: UnityEngine.LowLevel.PlayerLoopSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D3B2E0
		Ram Offset 0x183d3c4e0
		Virtual Method Slot: 65535
