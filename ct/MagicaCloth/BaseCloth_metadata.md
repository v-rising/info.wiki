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
		File Offset 0x03C5AB90
		Ram Offset 0x183c5bd90
		Virtual Method Slot: 65535

	Method: ResetCloth:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5AB40
		Ram Offset 0x183c5bd40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: resetStabilizationTime
			Type: System.Single
			Default Value: 
	Method: ResetCloth:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5AB30
		Ram Offset 0x183c5bd30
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
		File Offset 0x03C5ABC0
		Ram Offset 0x183c5bdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeScale
			Type: System.Single
			Default Value: 
	Method: GetTimeScale:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C59990
		Ram Offset 0x183c5ab90
		Virtual Method Slot: 65535

	Method: AddForce:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C58D60
		Ram Offset 0x183c59f60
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
		File Offset 0x0360D9B0
		Ram Offset 0x18360ebb0
		Virtual Method Slot: 65535

	Method: set_BlendWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5BB20
		Ram Offset 0x183c5cd20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: AddCollider:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C58CA0
		Ram Offset 0x183c59ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collider
			Type: MagicaCloth.ColliderComponent
			Default Value: 
	Method: RemoveCollider:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5A810
		Ram Offset 0x183c5ba10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collider
			Type: MagicaCloth.ColliderComponent
			Default Value: 
	Method: SetUpdateMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C94960
		Ram Offset 0x180c95b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: updateMode
			Type: MagicaCloth.PhysicsTeam/TeamUpdateMode
			Default Value: 
	Method: SetCullingMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C937D0
		Ram Offset 0x180c949d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cullingMode
			Type: MagicaCloth.PhysicsTeam/TeamCullingMode
			Default Value: 
	Method: Radius_SetRadius:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5A600
		Ram Offset 0x183c5b800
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
		File Offset 0x03C59BF0
		Ram Offset 0x183c5adf0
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
		File Offset 0x03C59A10
		Ram Offset 0x183c5ac10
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
		File Offset 0x03C5BA10
		Ram Offset 0x183c5cc10
		Virtual Method Slot: 65535

	Method: set_Gravity_GravityDirection:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5BEF0
		Ram Offset 0x183c5d0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Vector3
			Default Value: 
	Method: Drag_SetDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C59480
		Ram Offset 0x183c5a680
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
		File Offset 0x03C5B930
		Ram Offset 0x183c5cb30
		Virtual Method Slot: 65535

	Method: set_DistanceDisable_Active:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5BC00
		Ram Offset 0x183c5ce00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_DistanceDisable_ReferenceObject:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x03C5B990
		Ram Offset 0x183c5cb90
		Virtual Method Slot: 65535

	Method: set_DistanceDisable_ReferenceObject:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5BCA0
		Ram Offset 0x183c5cea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_DistanceDisable_Distance:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C5B950
		Ram Offset 0x183c5cb50
		Virtual Method Slot: 65535

	Method: set_DistanceDisable_Distance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5BC20
		Ram Offset 0x183c5ce20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_DistanceDisable_FadeDistance:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C5B970
		Ram Offset 0x183c5cb70
		Virtual Method Slot: 65535

	Method: set_DistanceDisable_FadeDistance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5BC60
		Ram Offset 0x183c5ce60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_ExternalForce_MassInfluence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C5B9B0
		Ram Offset 0x183c5cbb0
		Virtual Method Slot: 65535

	Method: set_ExternalForce_MassInfluence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5BCD0
		Ram Offset 0x183c5ced0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_ExternalForce_WindInfluence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C5B9D0
		Ram Offset 0x183c5cbd0
		Virtual Method Slot: 65535

	Method: set_ExternalForce_WindInfluence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5BD80
		Ram Offset 0x183c5cf80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_ExternalForce_WindRandomScale:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C5B9F0
		Ram Offset 0x183c5cbf0
		Virtual Method Slot: 65535

	Method: set_ExternalForce_WindRandomScale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5BE30
		Ram Offset 0x183c5d030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: WorldInfluence_SetMovementInfluence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5B5B0
		Ram Offset 0x183c5c7b0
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
		File Offset 0x03C5B6C0
		Ram Offset 0x183c5c8c0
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
		File Offset 0x03C5BA60
		Ram Offset 0x183c5cc60
		Virtual Method Slot: 65535

	Method: set_WorldInfluence_MaxMoveSpeed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5C090
		Ram Offset 0x183c5d290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_WorldInfluence_ResetAfterTeleport:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C5BA80
		Ram Offset 0x183c5cc80
		Virtual Method Slot: 65535

	Method: set_WorldInfluence_ResetAfterTeleport:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5C160
		Ram Offset 0x183c5d360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_WorldInfluence_TeleportDistance:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C5BAC0
		Ram Offset 0x183c5ccc0
		Virtual Method Slot: 65535

	Method: set_WorldInfluence_TeleportDistance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5C2F0
		Ram Offset 0x183c5d4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_WorldInfluence_TeleportRotation:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C5BB00
		Ram Offset 0x183c5cd00
		Virtual Method Slot: 65535

	Method: set_WorldInfluence_TeleportRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5C490
		Ram Offset 0x183c5d690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_WorldInfluence_TeleportMode:
		Accessibility: Public
		Return Type: MagicaCloth.ClothParams/TeleportMode
		File Offset 0x03C5BAE0
		Ram Offset 0x183c5cce0
		Virtual Method Slot: 65535

	Method: set_WorldInfluence_TeleportMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5C3C0
		Ram Offset 0x183c5d5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.ClothParams/TeleportMode
			Default Value: 
	Method: get_WorldInfluence_StabilizationTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C5BAA0
		Ram Offset 0x183c5cca0
		Virtual Method Slot: 65535

	Method: set_WorldInfluence_StabilizationTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5C230
		Ram Offset 0x183c5d430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: WorldInfluence_ReplaceInfluenceTarget:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5B450
		Ram Offset 0x183c5c650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_ColliderCollision_Active:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C5B910
		Ram Offset 0x183c5cb10
		Virtual Method Slot: 65535

	Method: set_ColliderCollision_Active:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5BB30
		Ram Offset 0x183c5cd30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_Penetration_Active:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C5BA40
		Ram Offset 0x183c5cc40
		Virtual Method Slot: 65535

	Method: set_Penetration_Active:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5BFD0
		Ram Offset 0x183c5d1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Penetration_SetMovingRadius:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5A4D0
		Ram Offset 0x183c5b6d0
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
		File Offset 0x03C59890
		Ram Offset 0x183c5aa90
		Virtual Method Slot: 18

	Method: get_Params:
		Accessibility: Public
		Return Type: MagicaCloth.ClothParams
		File Offset 0x00C829B0
		Ram Offset 0x180c83bb0
		Virtual Method Slot: 65535

	Method: get_ClothData:
		Accessibility: Public
		Return Type: MagicaCloth.ClothData
		File Offset 0x00C71E60
		Ram Offset 0x180c73060
		Virtual Method Slot: 65535

	Method: set_ClothData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A90
		Ram Offset 0x180c82c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.ClothData
			Default Value: 
	Method: get_ClothSelection:
		Accessibility: Public
		Return Type: MagicaCloth.SelectionData
		File Offset 0x00C82570
		Ram Offset 0x180c83770
		Virtual Method Slot: 65535

	Method: get_Setup:
		Accessibility: Public
		Return Type: MagicaCloth.ClothSetup
		File Offset 0x00C71ED0
		Ram Offset 0x180c730d0
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 46

	Method: OnValidate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03C5A490
		Ram Offset 0x183c5b690
		Virtual Method Slot: 47

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03C5A360
		Ram Offset 0x183c5b560
		Virtual Method Slot: 23

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03C59DB0
		Ram Offset 0x183c5afb0
		Virtual Method Slot: 26

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03C5A1A0
		Ram Offset 0x183c5b3a0
		Virtual Method Slot: 27

	Method: OnDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03C5A0D0
		Ram Offset 0x183c5b2d0
		Virtual Method Slot: 24

	Method: UpdateCullingMode:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03C5AEE0
		Ram Offset 0x183c5c0e0
		Virtual Method Slot: 33

		Parameter 0:
			Name: caller
			Type: MagicaCloth.CoreComponent
			Default Value: 
	Method: OnChangeCalculation:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03C59F70
		Ram Offset 0x183c5b170
		Virtual Method Slot: 34

	Method: GetCullRenderListCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C59750
		Ram Offset 0x183c5a950
		Virtual Method Slot: 65535

	Method: BaseClothInit:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03C58F20
		Ram Offset 0x183c5a120
		Virtual Method Slot: 65535

	Method: BaseClothDispose:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03C58E50
		Ram Offset 0x183c5a050
		Virtual Method Slot: 65535

	Method: ClothInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03C59140
		Ram Offset 0x183c5a340
		Virtual Method Slot: 48

	Method: ClothActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03C590D0
		Ram Offset 0x183c5a2d0
		Virtual Method Slot: 49

	Method: ClothInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03C59110
		Ram Offset 0x183c5a310
		Virtual Method Slot: 50

	Method: ClothDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
		File Offset 0x03C5AC60
		Ram Offset 0x183c5be60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: SetUseVertex:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03C5AD10
		Ram Offset 0x183c5bf10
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
		File Offset 0x03C59410
		Ram Offset 0x183c5a610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: act
			Type: System.Action`1<MagicaCloth.BaseMeshDeformer>
			Default Value: 
	Method: UpdateBlend:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5AD90
		Ram Offset 0x183c5bf90
		Virtual Method Slot: 65535

	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5A8B0
		Ram Offset 0x183c5bab0
		Virtual Method Slot: 40

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: ChangeUseUnityPhysics:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03C59040
		Ram Offset 0x183c5a240
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C59220
		Ram Offset 0x183c5a420
		Virtual Method Slot: 38

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x03C5B2C0
		Ram Offset 0x183c5c4c0
		Virtual Method Slot: 37

	Method: HasChangedParam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C59B40
		Ram Offset 0x183c5ad40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptype
			Type: MagicaCloth.ClothParams/ParamType
			Default Value: 
	Method: GetAllShareDataObject:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>
		File Offset 0x03C596D0
		Ram Offset 0x183c5a8d0
		Virtual Method Slot: 31

	Method: DuplicateShareDataObject:
		Accessibility: Public
		Return Type: MagicaCloth.ShareDataObject
		File Offset 0x03C595B0
		Ram Offset 0x183c5a7b0
		Virtual Method Slot: 32

		Parameter 0:
			Name: source
			Type: MagicaCloth.ShareDataObject
			Default Value: 
	Method: ResetClothInternal:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03C5A900
		Ram Offset 0x183c5bb00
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
		File Offset 0x03C5B7D0
		Ram Offset 0x183c5c9d0
		Virtual Method Slot: 65535
