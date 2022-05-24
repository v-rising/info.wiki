Type: MagicaCloth.ClothParams:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		MagicaCloth.ClothParams/TeleportMode
		MagicaCloth.ClothParams/AdjustMode
		MagicaCloth.ClothParams/PenetrationMode
		MagicaCloth.ClothParams/PenetrationAxis
		MagicaCloth.ClothParams/ParamType

	Field: radius
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x10
		Has Default: False

	Field: mass
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x18
		Has Default: False

	Field: useGravity
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: gravity
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x28
		Has Default: False

	Field: gravityDirection
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x30
		Has Default: False

	Field: useDrag
		Type: System.Boolean
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: drag
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x40
		Has Default: False

	Field: useMaxVelocity
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: maxVelocity
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x50
		Has Default: False

	Field: influenceTarget
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x58
		Has Default: False

	Field: maxMoveSpeed
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: maxRotationSpeed
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: worldMoveInfluence
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x68
		Has Default: False

	Field: worldRotationInfluence
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x70
		Has Default: False

	Field: massInfluence
		Type: System.Single
		Offset in Defining Type: 0x78
		Has Default: False

	Field: windInfluence
		Type: System.Single
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: windRandomScale
		Type: System.Single
		Offset in Defining Type: 0x80
		Has Default: False

	Field: useDistanceDisable
		Type: System.Boolean
		Offset in Defining Type: 0x84
		Has Default: False

	Field: disableReferenceObject
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x88
		Has Default: False

	Field: disableDistance
		Type: System.Single
		Offset in Defining Type: 0x90
		Has Default: False

	Field: disableFadeDistance
		Type: System.Single
		Offset in Defining Type: 0x94
		Has Default: False

	Field: useResetTeleport
		Type: System.Boolean
		Offset in Defining Type: 0x98
		Has Default: False

	Field: teleportDistance
		Type: System.Single
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: teleportRotation
		Type: System.Single
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: teleportMode
		Type: MagicaCloth.ClothParams/TeleportMode
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: resetStabilizationTime
		Type: System.Single
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: useClampDistanceRatio
		Type: System.Boolean
		Offset in Defining Type: 0xAC
		Has Default: False

	Field: clampDistanceMinRatio
		Type: System.Single
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: clampDistanceMaxRatio
		Type: System.Single
		Offset in Defining Type: 0xB4
		Has Default: False

	Field: clampDistanceVelocityInfluence
		Type: System.Single
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: useClampPositionLength
		Type: System.Boolean
		Offset in Defining Type: 0xBC
		Has Default: False

	Field: clampPositionLength
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: clampPositionRatioX
		Type: System.Single
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: clampPositionRatioY
		Type: System.Single
		Offset in Defining Type: 0xCC
		Has Default: False

	Field: clampPositionRatioZ
		Type: System.Single
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: clampPositionVelocityInfluence
		Type: System.Single
		Offset in Defining Type: 0xD4
		Has Default: False

	Field: useClampRotation
		Type: System.Boolean
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: clampRotationAngle
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: clampRotationVelocityLimit
		Type: System.Single
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: clampRotationVelocityInfluence
		Type: System.Single
		Offset in Defining Type: 0xEC
		Has Default: False

	Field: restoreDistanceVelocityInfluence
		Type: System.Single
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: structDistanceStiffness
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: useBendDistance
		Type: System.Boolean
		Offset in Defining Type: 0x100
		Has Default: False

	Field: bendDistanceMaxCount
		Type: System.Int32
		Offset in Defining Type: 0x104
		Has Default: False

	Field: bendDistanceStiffness
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x108
		Has Default: False

	Field: useNearDistance
		Type: System.Boolean
		Offset in Defining Type: 0x110
		Has Default: False

	Field: nearDistanceMaxCount
		Type: System.Int32
		Offset in Defining Type: 0x114
		Has Default: False

	Field: nearDistanceMaxDepth
		Type: System.Single
		Offset in Defining Type: 0x118
		Has Default: False

	Field: nearDistanceLength
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x120
		Has Default: False

	Field: nearDistanceStiffness
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x128
		Has Default: False

	Field: useRestoreRotation
		Type: System.Boolean
		Offset in Defining Type: 0x130
		Has Default: False

	Field: restoreRotation
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x138
		Has Default: False

	Field: restoreRotationVelocityInfluence
		Type: System.Single
		Offset in Defining Type: 0x140
		Has Default: False

	Field: useSpring
		Type: System.Boolean
		Offset in Defining Type: 0x144
		Has Default: False

	Field: springPower
		Type: System.Single
		Offset in Defining Type: 0x148
		Has Default: False

	Field: springRadius
		Type: System.Single
		Offset in Defining Type: 0x14C
		Has Default: False

	Field: springScaleX
		Type: System.Single
		Offset in Defining Type: 0x150
		Has Default: False

	Field: springScaleY
		Type: System.Single
		Offset in Defining Type: 0x154
		Has Default: False

	Field: springScaleZ
		Type: System.Single
		Offset in Defining Type: 0x158
		Has Default: False

	Field: springIntensity
		Type: System.Single
		Offset in Defining Type: 0x15C
		Has Default: False

	Field: springDirectionAtten
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x160
		Has Default: False

	Field: springDistanceAtten
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x168
		Has Default: False

	Field: adjustMode
		Type: MagicaCloth.ClothParams/AdjustMode
		Offset in Defining Type: 0x170
		Has Default: False

	Field: adjustRotationPower
		Type: System.Single
		Offset in Defining Type: 0x174
		Has Default: False

	Field: useTriangleBend
		Type: System.Boolean
		Offset in Defining Type: 0x178
		Has Default: False

	Field: triangleBend
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x180
		Has Default: False

	Field: useVolume
		Type: System.Boolean
		Offset in Defining Type: 0x188
		Has Default: False

	Field: maxVolumeLength
		Type: System.Single
		Offset in Defining Type: 0x18C
		Has Default: False

	Field: volumeStretchStiffness
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x190
		Has Default: False

	Field: volumeShearStiffness
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x198
		Has Default: False

	Field: useCollision
		Type: System.Boolean
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: friction
		Type: System.Single
		Offset in Defining Type: 0x1A4
		Has Default: False

	Field: staticFriction
		Type: System.Single
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: usePenetration
		Type: System.Boolean
		Offset in Defining Type: 0x1AC
		Has Default: False

	Field: penetrationMode
		Type: MagicaCloth.ClothParams/PenetrationMode
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: penetrationAxis
		Type: MagicaCloth.ClothParams/PenetrationAxis
		Offset in Defining Type: 0x1B4
		Has Default: False

	Field: penetrationMaxDepth
		Type: System.Single
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: penetrationConnectDistance
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: penetrationDistance
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: penetrationRadius
		Type: MagicaCloth.BezierParam
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: useLineAvarageRotation
		Type: System.Boolean
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: useFixedNonRotation
		Type: System.Boolean
		Offset in Defining Type: 0x1D9
		Has Default: False

	Field: changeSet
		Type: System.Collections.Generic.HashSet`1<MagicaCloth.ClothParams/ParamType>
		Offset in Defining Type: 0x1E0
		Has Default: False

	Method: SetChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D3E0
		Ram Offset 0x183c6e5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptype
			Type: MagicaCloth.ClothParams/ParamType
			Default Value: 
	Method: ChangedParam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C6CB60
		Ram Offset 0x183c6dd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptype
			Type: MagicaCloth.ClothParams/ParamType
			Default Value: 
	Method: ClearChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6CBC0
		Ram Offset 0x183c6ddc0
		Virtual Method Slot: 65535

	Method: GetParamHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6CD90
		Ram Offset 0x183c6df90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cloth
			Type: MagicaCloth.BaseCloth
			Default Value: 
		Parameter 1:
			Name: ptype
			Type: MagicaCloth.ClothParams/ParamType
			Default Value: 
	Method: SetRadius:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D6E0
		Ram Offset 0x183c6e8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sval
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: eval
			Type: System.Single
			Default Value: 
	Method: GetRadius:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6D2D0
		Ram Offset 0x183c6e4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: depth
			Type: System.Single
			Default Value: 
	Method: GetRadius:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: SetMass:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D660
		Ram Offset 0x183c6e860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sval
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: eval
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: useEval
			Type: System.Boolean
			Default Value: True
		Parameter 3:
			Name: cval
			Type: System.Single
			Default Value: 0
		Parameter 4:
			Name: useCval
			Type: System.Boolean
			Default Value: False
	Method: GetMass:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: SetGravity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D620
		Ram Offset 0x183c6e820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: sval
			Type: System.Single
			Default Value: -9.8
		Parameter 2:
			Name: eval
			Type: System.Single
			Default Value: -9.8
	Method: get_UseGravity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C81A50
		Ram Offset 0x180c82c50
		Virtual Method Slot: 65535

	Method: GetGravity:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x03C6CC80
		Ram Offset 0x183c6de80
		Virtual Method Slot: 65535

	Method: get_GravityDirection:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03C6E340
		Ram Offset 0x183c6f540
		Virtual Method Slot: 65535

	Method: set_GravityDirection:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6E490
		Ram Offset 0x183c6f690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Vector3
			Default Value: 
	Method: SetDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D5C0
		Ram Offset 0x183c6e7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: sval
			Type: System.Single
			Default Value: 0.015
		Parameter 2:
			Name: eval
			Type: System.Single
			Default Value: 0.015
	Method: get_UseDrag:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00F76EB0
		Ram Offset 0x180f780b0
		Virtual Method Slot: 65535

	Method: GetDrag:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x03C6CC10
		Ram Offset 0x183c6de10
		Virtual Method Slot: 65535

	Method: SetMaxVelocity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D6A0
		Ram Offset 0x183c6e8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: sval
			Type: System.Single
			Default Value: 3
		Parameter 2:
			Name: eval
			Type: System.Single
			Default Value: 3
	Method: get_UseMaxVelocity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C76AF0
		Ram Offset 0x180c77cf0
		Virtual Method Slot: 65535

	Method: GetMaxVelocity:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x03C6CCF0
		Ram Offset 0x183c6def0
		Virtual Method Slot: 65535

	Method: SetExternalForce:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D600
		Ram Offset 0x183c6e800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: massInfluence
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: windInfluence
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: windRandomScale
			Type: System.Single
			Default Value: 
	Method: get_MassInfluence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02B0E270
		Ram Offset 0x182b0f470
		Virtual Method Slot: 65535

	Method: set_MassInfluence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6E4A0
		Ram Offset 0x183c6f6a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_WindInfluence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E460
		Ram Offset 0x183c6f660
		Virtual Method Slot: 65535

	Method: set_WindInfluence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6E510
		Ram Offset 0x183c6f710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_WindRandomScale:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02B0DDD0
		Ram Offset 0x182b0efd0
		Virtual Method Slot: 65535

	Method: set_WindRandomScale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6E520
		Ram Offset 0x183c6f720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: SetWorldInfluence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D960
		Ram Offset 0x183c6eb60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxspeed
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: moveval
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: rotval
			Type: System.Single
			Default Value: 
	Method: GetWorldMoveInfluence:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x00C829B0
		Ram Offset 0x180c83bb0
		Virtual Method Slot: 65535

	Method: GetWorldRotationInfluence:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x00C71E50
		Ram Offset 0x180c73050
		Virtual Method Slot: 65535

	Method: GetInfluenceTarget:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x00C71F20
		Ram Offset 0x180c73120
		Virtual Method Slot: 65535

	Method: SetInfluenceTarget:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C82C60
		Ram Offset 0x180c83e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_MaxMoveSpeed:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02B0E370
		Ram Offset 0x182b0f570
		Virtual Method Slot: 65535

	Method: set_MaxMoveSpeed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6E4B0
		Ram Offset 0x183c6f6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_MaxRotationSpeed:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x026483A0
		Ram Offset 0x1826495a0
		Virtual Method Slot: 65535

	Method: set_MaxRotationSpeed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x012A17B0
		Ram Offset 0x1812a29b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: SetTeleport:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D880
		Ram Offset 0x183c6ea80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: distance
			Type: System.Single
			Default Value: 0.2
		Parameter 2:
			Name: rotation
			Type: System.Single
			Default Value: 45
		Parameter 3:
			Name: mode
			Type: MagicaCloth.ClothParams/TeleportMode
			Default Value: 0
	Method: get_UseResetTeleport:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02A34700
		Ram Offset 0x182a35900
		Virtual Method Slot: 65535

	Method: set_UseResetTeleport:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A34710
		Ram Offset 0x182a35910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_TeleportDistance:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01AE59D0
		Ram Offset 0x181ae6bd0
		Virtual Method Slot: 65535

	Method: set_TeleportDistance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6E4D0
		Ram Offset 0x183c6f6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_TeleportRotation:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01AE5990
		Ram Offset 0x181ae6b90
		Virtual Method Slot: 65535

	Method: set_TeleportRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6E4E0
		Ram Offset 0x183c6f6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_TeleportResetMode:
		Accessibility: Public
		Return Type: MagicaCloth.ClothParams/TeleportMode
		File Offset 0x00C88AA0
		Ram Offset 0x180c89ca0
		Virtual Method Slot: 65535

	Method: set_TeleportResetMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365BFE0
		Ram Offset 0x18365d1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.ClothParams/TeleportMode
			Default Value: 
	Method: get_ResetStabilizationTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E370
		Ram Offset 0x183c6f570
		Virtual Method Slot: 65535

	Method: set_ResetStabilizationTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6E4C0
		Ram Offset 0x183c6f6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: SetDistanceDisable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D560
		Ram Offset 0x183c6e760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: distance
			Type: System.Single
			Default Value: 20
		Parameter 2:
			Name: fadeDistance
			Type: System.Single
			Default Value: 5
		Parameter 3:
			Name: referenceObject
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_UseDistanceDisable:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00EB7370
		Ram Offset 0x180eb8570
		Virtual Method Slot: 65535

	Method: set_UseDistanceDisable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6E4F0
		Ram Offset 0x183c6f6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_DisableReferenceObject:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x00C82570
		Ram Offset 0x180c83770
		Virtual Method Slot: 65535

	Method: set_DisableReferenceObject:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C82DE0
		Ram Offset 0x180c83fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_DisableDistance:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E310
		Ram Offset 0x183c6f510
		Virtual Method Slot: 65535

	Method: set_DisableDistance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6E470
		Ram Offset 0x183c6f670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_DisableFadeDistance:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E320
		Ram Offset 0x183c6f520
		Virtual Method Slot: 65535

	Method: set_DisableFadeDistance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6E480
		Ram Offset 0x183c6f680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: SetClampDistanceRatio:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D440
		Ram Offset 0x183c6e640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: minval
			Type: System.Single
			Default Value: 0.1
		Parameter 2:
			Name: maxval
			Type: System.Single
			Default Value: 1.05
		Parameter 3:
			Name: influence
			Type: System.Single
			Default Value: 0.2
	Method: get_UseClampDistanceRatio:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02C39090
		Ram Offset 0x182c3a290
		Virtual Method Slot: 65535

	Method: get_ClampDistanceMinRatio:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E250
		Ram Offset 0x183c6f450
		Virtual Method Slot: 65535

	Method: get_ClampDistanceMaxRatio:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E230
		Ram Offset 0x183c6f430
		Virtual Method Slot: 65535

	Method: get_ClampDistanceVelocityInfluence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E270
		Ram Offset 0x183c6f470
		Virtual Method Slot: 65535

	Method: SetClampPositionLength:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D470
		Ram Offset 0x183c6e670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: sval
			Type: System.Single
			Default Value: 0.03
		Parameter 2:
			Name: eval
			Type: System.Single
			Default Value: 0.2
		Parameter 3:
			Name: ratioX
			Type: System.Single
			Default Value: 1
		Parameter 4:
			Name: ratioY
			Type: System.Single
			Default Value: 1
		Parameter 5:
			Name: ratioZ
			Type: System.Single
			Default Value: 1
		Parameter 6:
			Name: influence
			Type: System.Single
			Default Value: 0.2
	Method: get_UseClampPositionLength:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C6E400
		Ram Offset 0x183c6f600
		Virtual Method Slot: 65535

	Method: get_ClampPositionAxisRatio:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03C6E290
		Ram Offset 0x183c6f490
		Virtual Method Slot: 65535

	Method: GetClampPositionLength:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x00C862D0
		Ram Offset 0x180c874d0
		Virtual Method Slot: 65535

	Method: get_ClampPositionVelocityInfluence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E2B0
		Ram Offset 0x183c6f4b0
		Virtual Method Slot: 65535

	Method: SetClampRotationAngle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D4F0
		Ram Offset 0x183c6e6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: sval
			Type: System.Single
			Default Value: 30
		Parameter 2:
			Name: eval
			Type: System.Single
			Default Value: 30
		Parameter 3:
			Name: influence
			Type: System.Single
			Default Value: 0.2
	Method: get_UseClampRotation:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C94810
		Ram Offset 0x180c95a10
		Virtual Method Slot: 65535

	Method: GetClampRotationAngle:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x00C86220
		Ram Offset 0x180c87420
		Virtual Method Slot: 65535

	Method: get_ClampRotationVelocityInfluence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E2D0
		Ram Offset 0x183c6f4d0
		Virtual Method Slot: 65535

	Method: get_ClampRotationVelocityLimit:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E2F0
		Ram Offset 0x183c6f4f0
		Virtual Method Slot: 65535

	Method: SetRestoreDistance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D720
		Ram Offset 0x183c6e920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: influence
			Type: System.Single
			Default Value: 1
		Parameter 1:
			Name: structStiffness
			Type: System.Single
			Default Value: 1
	Method: get_RestoreDistanceVelocityInfluence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E380
		Ram Offset 0x183c6f580
		Virtual Method Slot: 65535

	Method: GetStructDistanceStiffness:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x00E22C50
		Ram Offset 0x180e23e50
		Virtual Method Slot: 65535

	Method: get_UseBendDistance:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00F664C0
		Ram Offset 0x180f676c0
		Virtual Method Slot: 65535

	Method: get_BendDistanceMaxCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6E220
		Ram Offset 0x183c6f420
		Virtual Method Slot: 65535

	Method: GetBendDistanceStiffness:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x00E22F80
		Ram Offset 0x180e24180
		Virtual Method Slot: 65535

	Method: get_UseNearDistance:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00F62580
		Ram Offset 0x180f63780
		Virtual Method Slot: 65535

	Method: get_NearDistanceMaxCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02B0DE20
		Ram Offset 0x182b0f020
		Virtual Method Slot: 65535

	Method: get_NearDistanceMaxDepth:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E360
		Ram Offset 0x183c6f560
		Virtual Method Slot: 65535

	Method: GetNearDistanceLength:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x011DA2F0
		Ram Offset 0x1811db4f0
		Virtual Method Slot: 65535

	Method: GetNearDistanceStiffness:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x02551060
		Ram Offset 0x182552260
		Virtual Method Slot: 65535

	Method: SetRestoreRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D760
		Ram Offset 0x183c6e960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: sval
			Type: System.Single
			Default Value: 0.02
		Parameter 2:
			Name: eval
			Type: System.Single
			Default Value: 0.001
		Parameter 3:
			Name: influence
			Type: System.Single
			Default Value: 0.3
	Method: get_UseRestoreRotation:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x012BA3E0
		Ram Offset 0x1812bb5e0
		Virtual Method Slot: 65535

	Method: GetRotationPower:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x012BA3C0
		Ram Offset 0x1812bb5c0
		Virtual Method Slot: 65535

	Method: get_RestoreRotationVelocityInfluence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E390
		Ram Offset 0x183c6f590
		Virtual Method Slot: 65535

	Method: SetSpring:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D830
		Ram Offset 0x183c6ea30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: power
			Type: System.Single
			Default Value: 0
		Parameter 2:
			Name: r
			Type: System.Single
			Default Value: 0
		Parameter 3:
			Name: sclx
			Type: System.Single
			Default Value: 1
		Parameter 4:
			Name: scly
			Type: System.Single
			Default Value: 1
		Parameter 5:
			Name: sclz
			Type: System.Single
			Default Value: 1
		Parameter 6:
			Name: intensity
			Type: System.Single
			Default Value: 1
	Method: SetSpringDirectionAtten:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D7B0
		Ram Offset 0x183c6e9b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sval
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: eval
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: cval
			Type: System.Single
			Default Value: 
	Method: SetSpringDistanceAtten:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D7F0
		Ram Offset 0x183c6e9f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sval
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: eval
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: cval
			Type: System.Single
			Default Value: 
	Method: get_UseSpring:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C6E440
		Ram Offset 0x183c6f640
		Virtual Method Slot: 65535

	Method: GetSpringPower:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6D350
		Ram Offset 0x183c6e550
		Virtual Method Slot: 65535

	Method: get_SpringRadius:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E3E0
		Ram Offset 0x183c6f5e0
		Virtual Method Slot: 65535

	Method: get_SpringRadiusScale:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03C6E3C0
		Ram Offset 0x183c6f5c0
		Virtual Method Slot: 65535

	Method: get_SpringIntensity:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E3B0
		Ram Offset 0x183c6f5b0
		Virtual Method Slot: 65535

	Method: GetSpringDirectionAtten:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6D2F0
		Ram Offset 0x183c6e4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ratio
			Type: System.Single
			Default Value: 
	Method: GetSpringDistanceAtten:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6D320
		Ram Offset 0x183c6e520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ratio
			Type: System.Single
			Default Value: 
	Method: SetAdjustRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D3D0
		Ram Offset 0x183c6e5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: amode
			Type: MagicaCloth.ClothParams/AdjustMode
			Default Value: 0
		Parameter 1:
			Name: power
			Type: System.Single
			Default Value: 0
	Method: get_AdjustRotationMode:
		Accessibility: Public
		Return Type: MagicaCloth.ClothParams/AdjustMode
		File Offset 0x03C6E1A0
		Ram Offset 0x183c6f3a0
		Virtual Method Slot: 65535

	Method: get_AdjustRotationVector:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03C6E1B0
		Ram Offset 0x183c6f3b0
		Virtual Method Slot: 65535

	Method: SetTriangleBend:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D8B0
		Ram Offset 0x183c6eab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: sval
			Type: System.Single
			Default Value: 0.03
		Parameter 2:
			Name: eval
			Type: System.Single
			Default Value: 0.03
	Method: get_UseTriangleBend:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C6E450
		Ram Offset 0x183c6f650
		Virtual Method Slot: 65535

	Method: GetTriangleBendPower:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6D370
		Ram Offset 0x183c6e570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: depth
			Type: System.Single
			Default Value: 
	Method: GetTriangleBendStiffness:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x03C6D3B0
		Ram Offset 0x183c6e5b0
		Virtual Method Slot: 65535

	Method: SetVolume:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D8F0
		Ram Offset 0x183c6eaf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: maxLength
			Type: System.Single
			Default Value: 0.05
		Parameter 2:
			Name: stiffness
			Type: System.Single
			Default Value: 0.5
		Parameter 3:
			Name: shear
			Type: System.Single
			Default Value: 0.5
	Method: get_UseVolume:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0238FB60
		Ram Offset 0x182390d60
		Virtual Method Slot: 65535

	Method: GetMaxVolumeLength:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6CD70
		Ram Offset 0x183c6df70
		Virtual Method Slot: 65535

	Method: GetVolumeStretchStiffness:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x03C6D3C0
		Ram Offset 0x183c6e5c0
		Virtual Method Slot: 65535

	Method: GetVolumeShearStiffness:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x03B39530
		Ram Offset 0x183b3a730
		Virtual Method Slot: 65535

	Method: SetCollision:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D540
		Ram Offset 0x183c6e740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: dynamicFriction
			Type: System.Single
			Default Value: 0.1
		Parameter 2:
			Name: staticFriction
			Type: System.Single
			Default Value: 0.03
	Method: get_UseCollision:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C6E410
		Ram Offset 0x183c6f610
		Virtual Method Slot: 65535

	Method: get_DynamicFriction:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E330
		Ram Offset 0x183c6f530
		Virtual Method Slot: 65535

	Method: get_StaticFriction:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E3F0
		Ram Offset 0x183c6f5f0
		Virtual Method Slot: 65535

	Method: get_UsePenetration:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C6E430
		Ram Offset 0x183c6f630
		Virtual Method Slot: 65535

	Method: set_UsePenetration:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6E500
		Ram Offset 0x183c6f700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: GetPenetrationMode:
		Accessibility: Public
		Return Type: MagicaCloth.ClothParams/PenetrationMode
		File Offset 0x02B0E150
		Ram Offset 0x182b0f350
		Virtual Method Slot: 65535

	Method: GetPenetrationAxis:
		Accessibility: Public
		Return Type: MagicaCloth.ClothParams/PenetrationAxis
		File Offset 0x02B0E240
		Ram Offset 0x182b0f440
		Virtual Method Slot: 65535

	Method: get_PenetrationMaxDepth:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0270EB90
		Ram Offset 0x18270fd90
		Virtual Method Slot: 65535

	Method: GetPenetrationConnectDistance:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x03424100
		Ram Offset 0x183425300
		Virtual Method Slot: 65535

	Method: GetPenetrationRadius:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x03C6D2C0
		Ram Offset 0x183c6e4c0
		Virtual Method Slot: 65535

	Method: GetPenetrationDistance:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x03C6D2B0
		Ram Offset 0x183c6e4b0
		Virtual Method Slot: 65535

	Method: get_UseLineAvarageRotation:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C6E420
		Ram Offset 0x183c6f620
		Virtual Method Slot: 65535

	Method: get_UseFixedNonRotation:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x012BA820
		Ram Offset 0x1812bba20
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6D9B0
		Ram Offset 0x183c6ebb0
		Virtual Method Slot: 65535
