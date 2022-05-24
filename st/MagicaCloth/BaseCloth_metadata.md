Type: MagicaCloth.BaseCloth:
	Base Class: 
		MagicaCloth.PhysicsTeam

	Interfaces:

	Nested Types:
		MagicaCloth.BaseCloth/<>c

	Field: clothParams
		Type: MagicaCloth.ClothParams
		Offset in Defining Type: 0x68
		Has Default: False

	Field: clothParamDataHashList
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: clothData
		Type: MagicaCloth.ClothData
		Offset in Defining Type: 0x78
		Has Default: False

	Field: clothDataHash
		Type: System.Int32
		Offset in Defining Type: 0x80
		Has Default: False

	Field: clothDataVersion
		Type: System.Int32
		Offset in Defining Type: 0x84
		Has Default: False

	Field: clothSelection
		Type: MagicaCloth.SelectionData
		Offset in Defining Type: 0x88
		Has Default: False

	Field: clothSelectionHash
		Type: System.Int32
		Offset in Defining Type: 0x90
		Has Default: False

	Field: clothSelectionVersion
		Type: System.Int32
		Offset in Defining Type: 0x94
		Has Default: False

	Field: cullRendererList
		Type: System.Collections.Generic.List`1<UnityEngine.Renderer>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: setup
		Type: MagicaCloth.ClothSetup
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: oldBlendRatio
		Type: System.Single
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: oldUpdateMode
		Type: MagicaCloth.PhysicsTeam/TeamUpdateMode
		Offset in Defining Type: 0xAC
		Has Default: False

	Field: oldCullingMode
		Type: MagicaCloth.PhysicsTeam/TeamCullingMode
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: ResetCloth:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020924A0
		Ram Offset 0x1820930a0
		Virtual Method Slot: 65535

	Method: ResetCloth:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02092450
		Ram Offset 0x182093050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: resetStabilizationTime
			Type: System.Single
			Default Value: 
	Method: ResetCloth:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02092440
		Ram Offset 0x182093040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teleportMode
			Type: MagicaCloth.ClothParams/TeleportMode
			Default Value: 
		Parameter 1:
			Name: resetStabilizationTime
			Type: System.Single
			Default Value: -1
	Method: SetTimeScale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020924D0
		Ram Offset 0x1820930d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeScale
			Type: System.Single
			Default Value: 
	Method: GetTimeScale:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020912A0
		Ram Offset 0x182091ea0
		Virtual Method Slot: 65535

	Method: AddForce:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02090670
		Ram Offset 0x182091270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: force
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: mode
			Type: MagicaCloth.PhysicsManagerTeamData/ForceMode
			Default Value: 
	Method: get_BlendWeight:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01A7D040
		Ram Offset 0x181a7dc40
		Virtual Method Slot: 65535

	Method: set_BlendWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02093430
		Ram Offset 0x182094030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: AddCollider:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020905B0
		Ram Offset 0x1820911b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collider
			Type: MagicaCloth.ColliderComponent
			Default Value: 
	Method: RemoveCollider:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02092120
		Ram Offset 0x182092d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collider
			Type: MagicaCloth.ColliderComponent
			Default Value: 
	Method: SetUpdateMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A010A0
		Ram Offset 0x181a01ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: updateMode
			Type: MagicaCloth.PhysicsTeam/TeamUpdateMode
			Default Value: 
	Method: SetCullingMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019FFF60
		Ram Offset 0x181a00b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cullingMode
			Type: MagicaCloth.PhysicsTeam/TeamCullingMode
			Default Value: 
	Method: Radius_SetRadius:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02091F10
		Ram Offset 0x182092b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startVal
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: endVal
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: curveVal
			Type: System.Single
			Default Value: 0
	Method: Mass_SetMass:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02091500
		Ram Offset 0x182092100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startVal
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: endVal
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: curveVal
			Type: System.Single
			Default Value: 0
	Method: Gravity_SetGravity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02091320
		Ram Offset 0x182091f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startVal
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: endVal
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: curveVal
			Type: System.Single
			Default Value: 0
	Method: get_Gravity_GravityDirection:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x02093320
		Ram Offset 0x182093f20
		Virtual Method Slot: 65535

	Method: set_Gravity_GravityDirection:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02093800
		Ram Offset 0x182094400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Vector3
			Default Value: 
	Method: Drag_SetDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02090D90
		Ram Offset 0x182091990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startVal
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: endVal
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: curveVal
			Type: System.Single
			Default Value: 0
	Method: get_DistanceDisable_Active:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02093240
		Ram Offset 0x182093e40
		Virtual Method Slot: 65535

	Method: set_DistanceDisable_Active:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02093510
		Ram Offset 0x182094110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_DistanceDisable_ReferenceObject:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x020932A0
		Ram Offset 0x182093ea0
		Virtual Method Slot: 65535

	Method: set_DistanceDisable_ReferenceObject:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020935B0
		Ram Offset 0x1820941b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_DistanceDisable_Distance:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02093260
		Ram Offset 0x182093e60
		Virtual Method Slot: 65535

	Method: set_DistanceDisable_Distance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02093530
		Ram Offset 0x182094130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_DistanceDisable_FadeDistance:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02093280
		Ram Offset 0x182093e80
		Virtual Method Slot: 65535

	Method: set_DistanceDisable_FadeDistance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02093570
		Ram Offset 0x182094170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_ExternalForce_MassInfluence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020932C0
		Ram Offset 0x182093ec0
		Virtual Method Slot: 65535

	Method: set_ExternalForce_MassInfluence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020935E0
		Ram Offset 0x1820941e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_ExternalForce_WindInfluence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020932E0
		Ram Offset 0x182093ee0
		Virtual Method Slot: 65535

	Method: set_ExternalForce_WindInfluence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02093690
		Ram Offset 0x182094290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_ExternalForce_WindRandomScale:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02093300
		Ram Offset 0x182093f00
		Virtual Method Slot: 65535

	Method: set_ExternalForce_WindRandomScale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02093740
		Ram Offset 0x182094340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: WorldInfluence_SetMovementInfluence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02092EC0
		Ram Offset 0x182093ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startVal
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: endVal
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: curveVal
			Type: System.Single
			Default Value: 0
	Method: WorldInfluence_SetRotationInfluence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02092FD0
		Ram Offset 0x182093bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startVal
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: endVal
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: curveVal
			Type: System.Single
			Default Value: 0
	Method: get_WorldInfluence_MaxMoveSpeed:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02093370
		Ram Offset 0x182093f70
		Virtual Method Slot: 65535

	Method: set_WorldInfluence_MaxMoveSpeed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020939A0
		Ram Offset 0x1820945a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_WorldInfluence_ResetAfterTeleport:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02093390
		Ram Offset 0x182093f90
		Virtual Method Slot: 65535

	Method: set_WorldInfluence_ResetAfterTeleport:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02093A70
		Ram Offset 0x182094670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_WorldInfluence_TeleportDistance:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020933D0
		Ram Offset 0x182093fd0
		Virtual Method Slot: 65535

	Method: set_WorldInfluence_TeleportDistance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02093C00
		Ram Offset 0x182094800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_WorldInfluence_TeleportRotation:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02093410
		Ram Offset 0x182094010
		Virtual Method Slot: 65535

	Method: set_WorldInfluence_TeleportRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02093DA0
		Ram Offset 0x1820949a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_WorldInfluence_TeleportMode:
		Accessibility: Public
		Return Type: MagicaCloth.ClothParams/TeleportMode
		File Offset 0x020933F0
		Ram Offset 0x182093ff0
		Virtual Method Slot: 65535

	Method: set_WorldInfluence_TeleportMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02093CD0
		Ram Offset 0x1820948d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.ClothParams/TeleportMode
			Default Value: 
	Method: get_WorldInfluence_StabilizationTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020933B0
		Ram Offset 0x182093fb0
		Virtual Method Slot: 65535

	Method: set_WorldInfluence_StabilizationTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02093B40
		Ram Offset 0x182094740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: WorldInfluence_ReplaceInfluenceTarget:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02092D60
		Ram Offset 0x182093960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_ColliderCollision_Active:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02093220
		Ram Offset 0x182093e20
		Virtual Method Slot: 65535

	Method: set_ColliderCollision_Active:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02093440
		Ram Offset 0x182094040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_Penetration_Active:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02093350
		Ram Offset 0x182093f50
		Virtual Method Slot: 65535

	Method: set_Penetration_Active:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020938E0
		Ram Offset 0x1820944e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Penetration_SetMovingRadius:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02091DE0
		Ram Offset 0x1820929e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startVal
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: endVal
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: curveVal
			Type: System.Single
			Default Value: 0
	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x020911A0
		Ram Offset 0x182091da0
		Virtual Method Slot: 18

	Method: get_Params:
		Accessibility: Public
		Return Type: MagicaCloth.ClothParams
		File Offset 0x0087E8A0
		Ram Offset 0x18087f4a0
		Virtual Method Slot: 65535

	Method: get_ClothData:
		Accessibility: Public
		Return Type: MagicaCloth.ClothData
		File Offset 0x007E8060
		Ram Offset 0x1807e8c60
		Virtual Method Slot: 65535

	Method: set_ClothData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C41CC0
		Ram Offset 0x180c428c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.ClothData
			Default Value: 
	Method: get_ClothSelection:
		Accessibility: Public
		Return Type: MagicaCloth.SelectionData
		File Offset 0x005DC520
		Ram Offset 0x1805dd120
		Virtual Method Slot: 65535

	Method: get_Setup:
		Accessibility: Public
		Return Type: MagicaCloth.ClothSetup
		File Offset 0x00D9BFF0
		Ram Offset 0x180d9cbf0
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 46

	Method: OnValidate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02091DA0
		Ram Offset 0x1820929a0
		Virtual Method Slot: 47

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02091C70
		Ram Offset 0x182092870
		Virtual Method Slot: 23

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x020916C0
		Ram Offset 0x1820922c0
		Virtual Method Slot: 26

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02091AB0
		Ram Offset 0x1820926b0
		Virtual Method Slot: 27

	Method: OnDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x020919E0
		Ram Offset 0x1820925e0
		Virtual Method Slot: 24

	Method: UpdateCullingMode:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x020927F0
		Ram Offset 0x1820933f0
		Virtual Method Slot: 33

		Parameter 0:
			Name: caller
			Type: MagicaCloth.CoreComponent
			Default Value: 
	Method: OnChangeCalculation:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02091880
		Ram Offset 0x182092480
		Virtual Method Slot: 34

	Method: GetCullRenderListCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02091060
		Ram Offset 0x182091c60
		Virtual Method Slot: 65535

	Method: BaseClothInit:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02090830
		Ram Offset 0x182091430
		Virtual Method Slot: 65535

	Method: BaseClothDispose:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02090760
		Ram Offset 0x182091360
		Virtual Method Slot: 65535

	Method: ClothInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02090A50
		Ram Offset 0x182091650
		Virtual Method Slot: 48

	Method: ClothActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x020909E0
		Ram Offset 0x1820915e0
		Virtual Method Slot: 49

	Method: ClothInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02090A20
		Ram Offset 0x182091620
		Virtual Method Slot: 50

	Method: ClothDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 51

	Method: UserFlag:
		Accessibility: Family
		Return Type: System.UInt32
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 52

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: UserTransform:
		Accessibility: Family
		Return Type: UnityEngine.Transform
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 53

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalPosition:
		Accessibility: Family
		Return Type: Unity.Mathematics.float3
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 54

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalRotation:
		Accessibility: Family
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 55

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: IsRequiresDeformer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 56

	Method: GetDeformer:
		Accessibility: Public
		Return Type: MagicaCloth.BaseMeshDeformer
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 57

	Method: GetMeshData:
		Accessibility: Family
		Return Type: MagicaCloth.MeshData
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 58

	Method: WorkerInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 59

	Method: SetUseMesh:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02092570
		Ram Offset 0x182093170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: SetUseVertex:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02092620
		Ram Offset 0x182093220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: SetDeformerUseVertex:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 60

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: deformer
			Type: MagicaCloth.BaseMeshDeformer
			Default Value: 
	Method: DeformerForEach:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02090D20
		Ram Offset 0x182091920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: act
			Type: System.Action`1<MagicaCloth.BaseMeshDeformer>
			Default Value: 
	Method: UpdateBlend:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020926A0
		Ram Offset 0x1820932a0
		Virtual Method Slot: 65535

	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020921C0
		Ram Offset 0x182092dc0
		Virtual Method Slot: 40

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: ChangeUseUnityPhysics:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02090950
		Ram Offset 0x182091550
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02090B30
		Ram Offset 0x182091730
		Virtual Method Slot: 38

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x02092BD0
		Ram Offset 0x1820937d0
		Virtual Method Slot: 37

	Method: HasChangedParam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02091450
		Ram Offset 0x182092050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptype
			Type: MagicaCloth.ClothParams/ParamType
			Default Value: 
	Method: GetAllShareDataObject:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>
		File Offset 0x02090FE0
		Ram Offset 0x182091be0
		Virtual Method Slot: 31

	Method: DuplicateShareDataObject:
		Accessibility: Public
		Return Type: MagicaCloth.ShareDataObject
		File Offset 0x02090EC0
		Ram Offset 0x182091ac0
		Virtual Method Slot: 32

		Parameter 0:
			Name: source
			Type: MagicaCloth.ShareDataObject
			Default Value: 
	Method: ResetClothInternal:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02092210
		Ram Offset 0x182092e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teleportMode
			Type: MagicaCloth.ClothParams/TeleportMode
			Default Value: 
		Parameter 1:
			Name: resetStabilizationTime
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x020930E0
		Ram Offset 0x182093ce0
		Virtual Method Slot: 65535
