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
		File Offset 0x020A4D00
		Ram Offset 0x1820a5900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptype
			Type: MagicaCloth.ClothParams/ParamType
			Default Value: 
	Method: ChangedParam:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x020A4480
		Ram Offset 0x1820a5080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptype
			Type: MagicaCloth.ClothParams/ParamType
			Default Value: 
	Method: ClearChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A44E0
		Ram Offset 0x1820a50e0
		Virtual Method Slot: 65535

	Method: GetParamHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x020A46B0
		Ram Offset 0x1820a52b0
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
		File Offset 0x020A5000
		Ram Offset 0x1820a5c00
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
		File Offset 0x020A4BF0
		Ram Offset 0x1820a57f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: depth
			Type: System.Single
			Default Value: 
	Method: GetRadius:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: SetMass:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A4F80
		Ram Offset 0x1820a5b80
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
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: SetGravity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A4F40
		Ram Offset 0x1820a5b40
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
		File Offset 0x00DB6D80
		Ram Offset 0x180db7980
		Virtual Method Slot: 65535

	Method: GetGravity:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x020A45A0
		Ram Offset 0x1820a51a0
		Virtual Method Slot: 65535

	Method: get_GravityDirection:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x020A5C60
		Ram Offset 0x1820a6860
		Virtual Method Slot: 65535

	Method: set_GravityDirection:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5DE0
		Ram Offset 0x1820a69e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Vector3
			Default Value: 
	Method: SetDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A4EE0
		Ram Offset 0x1820a5ae0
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
		File Offset 0x011282A0
		Ram Offset 0x181128ea0
		Virtual Method Slot: 65535

	Method: GetDrag:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x020A4530
		Ram Offset 0x1820a5130
		Virtual Method Slot: 65535

	Method: SetMaxVelocity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A4FC0
		Ram Offset 0x1820a5bc0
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
		File Offset 0x0082E730
		Ram Offset 0x18082f330
		Virtual Method Slot: 65535

	Method: GetMaxVelocity:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x020A4610
		Ram Offset 0x1820a5210
		Virtual Method Slot: 65535

	Method: SetExternalForce:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A4F20
		Ram Offset 0x1820a5b20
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
		File Offset 0x011DD1B0
		Ram Offset 0x1811dddb0
		Virtual Method Slot: 65535

	Method: set_MassInfluence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5DF0
		Ram Offset 0x1820a69f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_WindInfluence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5DB0
		Ram Offset 0x1820a69b0
		Virtual Method Slot: 65535

	Method: set_WindInfluence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5E70
		Ram Offset 0x1820a6a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_WindRandomScale:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011DCCF0
		Ram Offset 0x1811dd8f0
		Virtual Method Slot: 65535

	Method: set_WindRandomScale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5E80
		Ram Offset 0x1820a6a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: SetWorldInfluence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5280
		Ram Offset 0x1820a5e80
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
		File Offset 0x0087E8A0
		Ram Offset 0x18087f4a0
		Virtual Method Slot: 65535

	Method: GetWorldRotationInfluence:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x007E8010
		Ram Offset 0x1807e8c10
		Virtual Method Slot: 65535

	Method: GetInfluenceTarget:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x0087E890
		Ram Offset 0x18087f490
		Virtual Method Slot: 65535

	Method: SetInfluenceTarget:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E900
		Ram Offset 0x18087f500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_MaxMoveSpeed:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011DD2C0
		Ram Offset 0x1811ddec0
		Virtual Method Slot: 65535

	Method: set_MaxMoveSpeed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5E00
		Ram Offset 0x1820a6a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_MaxRotationSpeed:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00E0E290
		Ram Offset 0x180e0ee90
		Virtual Method Slot: 65535

	Method: set_MaxRotationSpeed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E0EE00
		Ram Offset 0x180e0fa00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: SetTeleport:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A51A0
		Ram Offset 0x1820a5da0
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
		File Offset 0x011232A0
		Ram Offset 0x181123ea0
		Virtual Method Slot: 65535

	Method: set_UseResetTeleport:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011232C0
		Ram Offset 0x181123ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_TeleportDistance:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x006161A0
		Ram Offset 0x180616da0
		Virtual Method Slot: 65535

	Method: set_TeleportDistance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5E20
		Ram Offset 0x1820a6a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_TeleportRotation:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00616160
		Ram Offset 0x180616d60
		Virtual Method Slot: 65535

	Method: set_TeleportRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5E40
		Ram Offset 0x1820a6a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_TeleportResetMode:
		Accessibility: Public
		Return Type: MagicaCloth.ClothParams/TeleportMode
		File Offset 0x019F5270
		Ram Offset 0x1819f5e70
		Virtual Method Slot: 65535

	Method: set_TeleportResetMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5E30
		Ram Offset 0x1820a6a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.ClothParams/TeleportMode
			Default Value: 
	Method: get_ResetStabilizationTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5C90
		Ram Offset 0x1820a6890
		Virtual Method Slot: 65535

	Method: set_ResetStabilizationTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5E10
		Ram Offset 0x1820a6a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: SetDistanceDisable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A4E80
		Ram Offset 0x1820a5a80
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
		File Offset 0x020A5D50
		Ram Offset 0x1820a6950
		Virtual Method Slot: 65535

	Method: set_UseDistanceDisable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5E50
		Ram Offset 0x1820a6a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_DisableReferenceObject:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x005DC520
		Ram Offset 0x1805dd120
		Virtual Method Slot: 65535

	Method: set_DisableReferenceObject:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00ED6CC0
		Ram Offset 0x180ed78c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_DisableDistance:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5C30
		Ram Offset 0x1820a6830
		Virtual Method Slot: 65535

	Method: set_DisableDistance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5DC0
		Ram Offset 0x1820a69c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_DisableFadeDistance:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5C40
		Ram Offset 0x1820a6840
		Virtual Method Slot: 65535

	Method: set_DisableFadeDistance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5DD0
		Ram Offset 0x1820a69d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: SetClampDistanceRatio:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A4D60
		Ram Offset 0x1820a5960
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
		File Offset 0x020A5D20
		Ram Offset 0x1820a6920
		Virtual Method Slot: 65535

	Method: get_ClampDistanceMinRatio:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5B70
		Ram Offset 0x1820a6770
		Virtual Method Slot: 65535

	Method: get_ClampDistanceMaxRatio:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5B50
		Ram Offset 0x1820a6750
		Virtual Method Slot: 65535

	Method: get_ClampDistanceVelocityInfluence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5B90
		Ram Offset 0x1820a6790
		Virtual Method Slot: 65535

	Method: SetClampPositionLength:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A4D90
		Ram Offset 0x1820a5990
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
		File Offset 0x020A5D30
		Ram Offset 0x1820a6930
		Virtual Method Slot: 65535

	Method: get_ClampPositionAxisRatio:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x020A5BB0
		Ram Offset 0x1820a67b0
		Virtual Method Slot: 65535

	Method: GetClampPositionLength:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x00CD07B0
		Ram Offset 0x180cd13b0
		Virtual Method Slot: 65535

	Method: get_ClampPositionVelocityInfluence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5BD0
		Ram Offset 0x1820a67d0
		Virtual Method Slot: 65535

	Method: SetClampRotationAngle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A4E10
		Ram Offset 0x1820a5a10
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
		File Offset 0x01A00F70
		Ram Offset 0x181a01b70
		Virtual Method Slot: 65535

	Method: GetClampRotationAngle:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x00824EC0
		Ram Offset 0x180825ac0
		Virtual Method Slot: 65535

	Method: get_ClampRotationVelocityInfluence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5BF0
		Ram Offset 0x1820a67f0
		Virtual Method Slot: 65535

	Method: get_ClampRotationVelocityLimit:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5C10
		Ram Offset 0x1820a6810
		Virtual Method Slot: 65535

	Method: SetRestoreDistance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5040
		Ram Offset 0x1820a5c40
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
		File Offset 0x020A5CA0
		Ram Offset 0x1820a68a0
		Virtual Method Slot: 65535

	Method: GetStructDistanceStiffness:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x018BD370
		Ram Offset 0x1818bdf70
		Virtual Method Slot: 65535

	Method: get_UseBendDistance:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BD1A30
		Ram Offset 0x180bd2630
		Virtual Method Slot: 65535

	Method: get_BendDistanceMaxCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x020A5B40
		Ram Offset 0x1820a6740
		Virtual Method Slot: 65535

	Method: GetBendDistanceStiffness:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x01FC2820
		Ram Offset 0x181fc3420
		Virtual Method Slot: 65535

	Method: get_UseNearDistance:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C3CCE0
		Ram Offset 0x180c3d8e0
		Virtual Method Slot: 65535

	Method: get_NearDistanceMaxCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x011DCD40
		Ram Offset 0x1811dd940
		Virtual Method Slot: 65535

	Method: get_NearDistanceMaxDepth:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5C80
		Ram Offset 0x1820a6880
		Virtual Method Slot: 65535

	Method: GetNearDistanceLength:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x007E7F90
		Ram Offset 0x1807e8b90
		Virtual Method Slot: 65535

	Method: GetNearDistanceStiffness:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x00D79D50
		Ram Offset 0x180d7a950
		Virtual Method Slot: 65535

	Method: SetRestoreRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5080
		Ram Offset 0x1820a5c80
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
		File Offset 0x00F82410
		Ram Offset 0x180f83010
		Virtual Method Slot: 65535

	Method: GetRotationPower:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x00D79D30
		Ram Offset 0x180d7a930
		Virtual Method Slot: 65535

	Method: get_RestoreRotationVelocityInfluence:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5CB0
		Ram Offset 0x1820a68b0
		Virtual Method Slot: 65535

	Method: SetSpring:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5150
		Ram Offset 0x1820a5d50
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
		File Offset 0x020A50D0
		Ram Offset 0x1820a5cd0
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
		File Offset 0x020A5110
		Ram Offset 0x1820a5d10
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
		File Offset 0x020A5D90
		Ram Offset 0x1820a6990
		Virtual Method Slot: 65535

	Method: GetSpringPower:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A4C70
		Ram Offset 0x1820a5870
		Virtual Method Slot: 65535

	Method: get_SpringRadius:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5D00
		Ram Offset 0x1820a6900
		Virtual Method Slot: 65535

	Method: get_SpringRadiusScale:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x020A5CE0
		Ram Offset 0x1820a68e0
		Virtual Method Slot: 65535

	Method: get_SpringIntensity:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5CD0
		Ram Offset 0x1820a68d0
		Virtual Method Slot: 65535

	Method: GetSpringDirectionAtten:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A4C10
		Ram Offset 0x1820a5810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ratio
			Type: System.Single
			Default Value: 
	Method: GetSpringDistanceAtten:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A4C40
		Ram Offset 0x1820a5840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ratio
			Type: System.Single
			Default Value: 
	Method: SetAdjustRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A4CF0
		Ram Offset 0x1820a58f0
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
		File Offset 0x020A5AC0
		Ram Offset 0x1820a66c0
		Virtual Method Slot: 65535

	Method: get_AdjustRotationVector:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x020A5AD0
		Ram Offset 0x1820a66d0
		Virtual Method Slot: 65535

	Method: SetTriangleBend:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A51D0
		Ram Offset 0x1820a5dd0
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
		File Offset 0x020A5DA0
		Ram Offset 0x1820a69a0
		Virtual Method Slot: 65535

	Method: GetTriangleBendPower:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A4C90
		Ram Offset 0x1820a5890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: depth
			Type: System.Single
			Default Value: 
	Method: GetTriangleBendStiffness:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x020A4CD0
		Ram Offset 0x1820a58d0
		Virtual Method Slot: 65535

	Method: SetVolume:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5210
		Ram Offset 0x1820a5e10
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
		File Offset 0x00C45920
		Ram Offset 0x180c46520
		Virtual Method Slot: 65535

	Method: GetMaxVolumeLength:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A4690
		Ram Offset 0x1820a5290
		Virtual Method Slot: 65535

	Method: GetVolumeStretchStiffness:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x020A4CE0
		Ram Offset 0x1820a58e0
		Virtual Method Slot: 65535

	Method: GetVolumeShearStiffness:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x01FCCD60
		Ram Offset 0x181fcd960
		Virtual Method Slot: 65535

	Method: SetCollision:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A4E60
		Ram Offset 0x1820a5a60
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
		File Offset 0x020A5D40
		Ram Offset 0x1820a6940
		Virtual Method Slot: 65535

	Method: get_DynamicFriction:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5C50
		Ram Offset 0x1820a6850
		Virtual Method Slot: 65535

	Method: get_StaticFriction:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5D10
		Ram Offset 0x1820a6910
		Virtual Method Slot: 65535

	Method: get_UsePenetration:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x020A5D80
		Ram Offset 0x1820a6980
		Virtual Method Slot: 65535

	Method: set_UsePenetration:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5E60
		Ram Offset 0x1820a6a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: GetPenetrationMode:
		Accessibility: Public
		Return Type: MagicaCloth.ClothParams/PenetrationMode
		File Offset 0x011DD090
		Ram Offset 0x1811ddc90
		Virtual Method Slot: 65535

	Method: GetPenetrationAxis:
		Accessibility: Public
		Return Type: MagicaCloth.ClothParams/PenetrationAxis
		File Offset 0x011DD180
		Ram Offset 0x1811ddd80
		Virtual Method Slot: 65535

	Method: get_PenetrationMaxDepth:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00EE48F0
		Ram Offset 0x180ee54f0
		Virtual Method Slot: 65535

	Method: GetPenetrationConnectDistance:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x018DB890
		Ram Offset 0x1818dc490
		Virtual Method Slot: 65535

	Method: GetPenetrationRadius:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x020A4BE0
		Ram Offset 0x1820a57e0
		Virtual Method Slot: 65535

	Method: GetPenetrationDistance:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x020A4BD0
		Ram Offset 0x1820a57d0
		Virtual Method Slot: 65535

	Method: get_UseLineAvarageRotation:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x020A5D70
		Ram Offset 0x1820a6970
		Virtual Method Slot: 65535

	Method: get_UseFixedNonRotation:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x020A5D60
		Ram Offset 0x1820a6960
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A52D0
		Ram Offset 0x1820a5ed0
		Virtual Method Slot: 65535
