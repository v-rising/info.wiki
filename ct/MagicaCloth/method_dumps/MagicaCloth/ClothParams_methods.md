Type: ClothParams


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetChangeParam(MagicaCloth.ClothParams/ParamType ptype)
		System.Int32 local2 = ptype.value__
		System.Collections.Generic.HashSet`1<MagicaCloth.ClothParams/ParamType> changeSet = this.changeSet

		System.Boolean boolean = changeSet.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean ChangedParam(MagicaCloth.ClothParams/ParamType ptype)
		System.Int32 local2 = ptype.value__
		System.Collections.Generic.HashSet`1<MagicaCloth.ClothParams/ParamType> changeSet = this.changeSet

		System.Boolean boolean = changeSet.Contains()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void ClearChangeParam()
		System.Collections.Generic.HashSet`1<MagicaCloth.ClothParams/ParamType> changeSet = this.changeSet

		changeSet.Clear()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Int32 GetParamHash(MagicaCloth.BaseCloth cloth, MagicaCloth.ClothParams/ParamType ptype)
		System.Int32 local3 = ptype.value__
		ulong local4 = 0

		if (Single <= 15)
		     += constant11
		    UnityEngine.Transform influenceTarget = this.influenceTarget

		    System.Boolean boolean = UnityEngine.Object.op_Implicit(influenceTarget) //(Object exists)

		    if (boolean != False)
		        System.Boolean useClampDistanceRatio = this.useClampDistanceRatio

		        while (useClampDistanceRatio != False)

		            System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash(local10) //(Object data)
		        endif
                
		        return local4
		    endwhile
            
		    goto INSN_183C6E096
            
		    System.Boolean useBendDistance = this.useBendDistance

		    if (useBendDistance == False)
                goto INSN_183C6E115
            endif

		    System.Int32 dataHash2 = MagicaCloth.DataHashExtensions.GetDataHash(useBendDistance) //(Object data)

		    System.Int32 dataHash3 = MagicaCloth.DataHashExtensions.GetDataHash(local19) //(Object data)
		    dataHash2 += dataHash3

		    INSN_183C6E115:
		    System.Boolean useNearDistance = this.useNearDistance

		    if (useNearDistance != False)

		        System.Int32 dataHash4 = MagicaCloth.DataHashExtensions.GetDataHash(local23) //(Object data)
		        dataHash2 += dataHash4

		        System.Int32 dataHash5 = MagicaCloth.DataHashExtensions.GetDataHash(local27) //(Object data)
		        dataHash2 += dataHash5

		        System.Int32 dataHash6 = MagicaCloth.DataHashExtensions.GetDataHash(local31) //(Object data)
		        dataHash2 += dataHash6
		        System.Boolean useSpring = this.useSpring

		        if (useSpring != False)

		            System.Int32 dataHash7 = MagicaCloth.DataHashExtensions.GetDataHash(local36) //(Object data)

		            System.Int32 dataHash8 = MagicaCloth.DataHashExtensions.GetDataHash(local40) //(Object data)
		            dataHash7 += dataHash8

		            System.Int32 dataHash9 = MagicaCloth.DataHashExtensions.GetDataHash(local44) //(Object data)
		            dataHash7 += dataHash9

		            System.Int32 dataHash10 = MagicaCloth.DataHashExtensions.GetDataHash(local48) //(Object data)
		            dataHash7 += dataHash10

		            System.Int32 dataHash11 = MagicaCloth.DataHashExtensions.GetDataHash(local52) //(Object data)
		            MagicaCloth.BezierParam springDirectionAtten = this.springDirectionAtten
		            dataHash7 += dataHash11

		            System.Int32 dataHash12 = springDirectionAtten.GetDataHash()
		            MagicaCloth.BezierParam springDistanceAtten = this.springDistanceAtten

		            System.Int32 dataHash13 = springDistanceAtten.GetDataHash()

		            if (this.useCollision != dataHash2)
		                MagicaCloth.PhysicsTeamData teamData = cloth.teamData
		                System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> colliderList = teamData.colliderList

		                System.Int32 dataHash14 = MagicaCloth.DataHashExtensions.GetDataHash<MagicaCloth.ColliderComponent>(colliderList) //(List`1 data)
		                System.Boolean usePenetration = this.usePenetration

		                if (usePenetration != False)

		                    System.Int32 dataHash15 = MagicaCloth.DataHashExtensions.GetDataHash(usePenetration) //(Object data)
		                    dataHash2 = dataHash15

		                    System.Int32 dataHash16 = MagicaCloth.DataHashExtensions.GetDataHash(local70) //(Object data)
		                    dataHash2 += dataHash16
		                    MagicaCloth.ClothParams/PenetrationMode penetrationMode = this.penetrationMode

		                    if (penetrationMode != 0)
                                goto INSN_183C6E3C4
                            endif

		                    System.Int32 dataHash17 = MagicaCloth.DataHashExtensions.GetDataHash(local75) //(Object data)
		                    dataHash2 += dataHash17

		                    System.Int32 dataHash18 = MagicaCloth.DataHashExtensions.GetDataHash(local79) //(Object data)
		                    dataHash2 += dataHash18
		                    MagicaCloth.ClothParams/PenetrationMode penetrationMode2 = this.penetrationMode

		                    INSN_183C6E3C4:

		                    if (penetrationMode2 == 1)

		                        System.Int32 dataHash19 = MagicaCloth.DataHashExtensions.GetDataHash(local84) //(Object data)
		                        MagicaCloth.BezierParam penetrationConnectDistance = this.penetrationConnectDistance

		                        System.Int32 dataHash20 = penetrationConnectDistance.GetDataHash()
		                        MagicaCloth.PhysicsTeamData teamData2 = cloth.teamData
		                        System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> colliderList2 = teamData2.colliderList

		                        System.Int32 dataHash21 = MagicaCloth.DataHashExtensions.GetDataHash<MagicaCloth.ColliderComponent>(colliderList2) //(List`1 data)
		                        MagicaCloth.PhysicsTeamData teamData3 = cloth.teamData
		                        System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> penetrationIgnoreColliderList = teamData3.penetrationIgnoreColliderList

		                        System.Int32 dataHash22 = MagicaCloth.DataHashExtensions.GetDataHash<MagicaCloth.ColliderComponent>(penetrationIgnoreColliderList) //(List`1 data)
		                        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetRadius(System.Single sval, System.Single eval)
		MagicaCloth.BezierParam radius = this.radius
		radius.startValue = sval
		radius.endValue = eval
		radius.useEndValue = True
		radius.curveValue = 0
		radius.useCurveValue = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single GetRadius(System.Single depth)
		MagicaCloth.BezierParam radius = this.radius

		System.Single single = radius.Evaluate(depth) //(Single x)
		return single
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetRadius()
		MagicaCloth.BezierParam radius = this.radius
		return radius



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetMass(System.Single sval, System.Single eval, System.Boolean useEval, System.Single cval, System.Boolean useCval)
		MagicaCloth.BezierParam mass = this.mass
		mass.curveValue = 0
		mass.useCurveValue = 0
		mass.startValue = sval
		mass.endValue = eval
		mass.useEndValue = useEval
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetMass()
		MagicaCloth.BezierParam mass = this.mass
		return mass



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetGravity(System.Boolean sw, System.Single sval, System.Single eval)
		MagicaCloth.BezierParam gravity = this.gravity
		this.useGravity = sw
		gravity.startValue = sval
		gravity.endValue = eval
		gravity.useEndValue = True
		gravity.curveValue = 0
		gravity.useCurveValue = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseGravity()
		System.Boolean useGravity = this.useGravity
		return useGravity



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetGravity()

		if (this.useGravity == False)
		    MagicaCloth.BezierParam bezierParam = new MagicaCloth.BezierParam()

		    bezierParam..ctor()
		    ulong local3 = 0
		    bezierParam.startValue = local3
		    bezierParam.useEndValue = local3
		    bezierParam.curveValue = local3
		    bezierParam.useCurveValue = local3
		    return bezierParam
		endif
        
		MagicaCloth.BezierParam gravity = this.gravity
		return gravity



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	UnityEngine.Vector3 get_GravityDirection()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void set_GravityDirection(UnityEngine.Vector3 value)
		System.Single single = value.z
		this.gravityDirection.z = single
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetDrag(System.Boolean sw, System.Single sval, System.Single eval)
		MagicaCloth.BezierParam drag = this.drag
		this.useDrag = sw
		drag.startValue = sval
		drag.endValue = eval
		drag.useEndValue = True
		drag.curveValue = 0
		drag.useCurveValue = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseDrag()
		System.Boolean useDrag = this.useDrag
		return useDrag



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetDrag()

		if (this.useDrag == False)
		    MagicaCloth.BezierParam bezierParam = new MagicaCloth.BezierParam()

		    bezierParam..ctor()
		    ulong local3 = 0
		    bezierParam.startValue = local3
		    bezierParam.useEndValue = local3
		    bezierParam.curveValue = local3
		    bezierParam.useCurveValue = local3
		    return bezierParam
		endif
        
		MagicaCloth.BezierParam drag = this.drag
		return drag



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetMaxVelocity(System.Boolean sw, System.Single sval, System.Single eval)
		MagicaCloth.BezierParam maxVelocity = this.maxVelocity
		this.useMaxVelocity = sw
		maxVelocity.startValue = sval
		maxVelocity.endValue = eval
		maxVelocity.useEndValue = True
		maxVelocity.curveValue = 0
		maxVelocity.useCurveValue = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseMaxVelocity()
		System.Boolean useMaxVelocity = this.useMaxVelocity
		return useMaxVelocity



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetMaxVelocity()

		if (this.useMaxVelocity == False)
		    MagicaCloth.BezierParam bezierParam = new MagicaCloth.BezierParam()

		    bezierParam..ctor()
		    bezierParam.startValue = 1000
		    bezierParam.endValue = 1000
		    bezierParam.useEndValue = False
		    bezierParam.curveValue = 0
		    bezierParam.useCurveValue = False
		    return bezierParam
		endif
        
		MagicaCloth.BezierParam maxVelocity = this.maxVelocity
		return maxVelocity



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetExternalForce(System.Single massInfluence, System.Single windInfluence, System.Single windRandomScale)
		this.massInfluence = massInfluence
		this.windInfluence = windInfluence
		this.windRandomScale = windRandomScale
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_MassInfluence()
		System.Single massInfluence = this.massInfluence
		return massInfluence



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void set_MassInfluence(System.Single value)
		this.massInfluence = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_WindInfluence()
		System.Single windInfluence = this.windInfluence
		return windInfluence



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void set_WindInfluence(System.Single value)
		this.windInfluence = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_WindRandomScale()
		System.Single windRandomScale = this.windRandomScale
		return windRandomScale



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void set_WindRandomScale(System.Single value)
		this.windRandomScale = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetWorldInfluence(System.Single maxspeed, System.Single moveval, System.Single rotval)
		MagicaCloth.BezierParam worldMoveInfluence = this.worldMoveInfluence
		this.maxMoveSpeed = maxspeed
		ulong local5 = 0
		worldMoveInfluence.startValue = moveval
		worldMoveInfluence.curveValue = local5
		worldMoveInfluence.useCurveValue = local5
		worldMoveInfluence.endValue = moveval
		worldMoveInfluence.useEndValue = False
		MagicaCloth.BezierParam worldRotationInfluence = this.worldRotationInfluence
		worldRotationInfluence.startValue = rotval
		worldRotationInfluence.endValue = rotval
		worldRotationInfluence.useEndValue = local5
		worldRotationInfluence.curveValue = local5
		worldRotationInfluence.useCurveValue = local5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetWorldMoveInfluence()
		MagicaCloth.BezierParam worldMoveInfluence = this.worldMoveInfluence
		return worldMoveInfluence



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetWorldRotationInfluence()
		MagicaCloth.BezierParam worldRotationInfluence = this.worldRotationInfluence
		return worldRotationInfluence



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	UnityEngine.Transform GetInfluenceTarget()
		UnityEngine.Transform influenceTarget = this.influenceTarget
		return influenceTarget



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetInfluenceTarget(UnityEngine.Transform t)
		this.influenceTarget = t



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_MaxMoveSpeed()
		System.Single maxMoveSpeed = this.maxMoveSpeed
		return maxMoveSpeed



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void set_MaxMoveSpeed(System.Single value)
		this.maxMoveSpeed = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_MaxRotationSpeed()
		System.Single maxRotationSpeed = this.maxRotationSpeed
		return maxRotationSpeed



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void set_MaxRotationSpeed(System.Single value)
		this.maxRotationSpeed = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetTeleport(System.Boolean sw, System.Single distance, System.Single rotation, MagicaCloth.ClothParams/TeleportMode mode)
		this.teleportMode = 0
		this.teleportDistance = distance
		this.teleportRotation = rotation
		this.useResetTeleport = sw
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseResetTeleport()
		System.Boolean useResetTeleport = this.useResetTeleport
		return useResetTeleport



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void set_UseResetTeleport(System.Boolean value)
		this.useResetTeleport = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_TeleportDistance()
		System.Single teleportDistance = this.teleportDistance
		return teleportDistance



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void set_TeleportDistance(System.Single value)
		this.teleportDistance = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_TeleportRotation()
		System.Single teleportRotation = this.teleportRotation
		return teleportRotation



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void set_TeleportRotation(System.Single value)
		this.teleportRotation = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.ClothParams/TeleportMode get_TeleportResetMode()
		MagicaCloth.ClothParams/TeleportMode teleportMode = this.teleportMode
		return teleportMode



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void set_TeleportResetMode(MagicaCloth.ClothParams/TeleportMode value)
		this.teleportMode = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_ResetStabilizationTime()
		System.Single resetStabilizationTime = this.resetStabilizationTime
		return resetStabilizationTime



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void set_ResetStabilizationTime(System.Single value)
		this.resetStabilizationTime = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetDistanceDisable(System.Boolean sw, System.Single distance, System.Single fadeDistance, UnityEngine.Transform referenceObject)
		this.useDistanceDisable = sw
		this.disableReferenceObject = 0
		this.disableDistance = distance
		this.disableFadeDistance = fadeDistance
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseDistanceDisable()
		System.Boolean useDistanceDisable = this.useDistanceDisable
		return useDistanceDisable



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void set_UseDistanceDisable(System.Boolean value)
		this.useDistanceDisable = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	UnityEngine.Transform get_DisableReferenceObject()
		UnityEngine.Transform disableReferenceObject = this.disableReferenceObject
		return disableReferenceObject



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void set_DisableReferenceObject(UnityEngine.Transform value)
		this.disableReferenceObject = value



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_DisableDistance()
		System.Single disableDistance = this.disableDistance
		return disableDistance



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void set_DisableDistance(System.Single value)
		this.disableDistance = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_DisableFadeDistance()
		System.Single disableFadeDistance = this.disableFadeDistance
		return disableFadeDistance



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void set_DisableFadeDistance(System.Single value)
		this.disableFadeDistance = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetClampDistanceRatio(System.Boolean sw, System.Single minval, System.Single maxval, System.Single influence)
		this.clampDistanceVelocityInfluence = 0
		this.clampDistanceMinRatio = minval
		this.clampDistanceMaxRatio = maxval
		this.useClampDistanceRatio = sw
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseClampDistanceRatio()
		System.Boolean useClampDistanceRatio = this.useClampDistanceRatio
		return useClampDistanceRatio



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_ClampDistanceMinRatio()

		if (this.useClampDistanceRatio != False)
		    System.Single clampDistanceMinRatio = this.clampDistanceMinRatio
		    return clampDistanceMinRatio
		endif
        
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_ClampDistanceMaxRatio()

		if (this.useClampDistanceRatio != False)
		    System.Single clampDistanceMaxRatio = this.clampDistanceMaxRatio
		    return clampDistanceMaxRatio
		endif
        
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_ClampDistanceVelocityInfluence()

		if (this.useClampDistanceRatio != False)
		    System.Single clampDistanceVelocityInfluence = this.clampDistanceVelocityInfluence
		    return clampDistanceVelocityInfluence
		endif
        
		return constant2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetClampPositionLength(System.Boolean sw, System.Single sval, System.Single eval, System.Single ratioX, System.Single ratioY, System.Single ratioZ, System.Single influence)
		MagicaCloth.BezierParam clampPositionLength = this.clampPositionLength
		this.useClampPositionLength = sw
		clampPositionLength.startValue = sval
		clampPositionLength.endValue = eval
		clampPositionLength.useEndValue = True
		clampPositionLength.curveValue = 0
		clampPositionLength.useCurveValue = False
		this.clampPositionRatioX = 0
		this.clampPositionRatioY = 0
		this.clampPositionRatioZ = 0
		this.clampPositionVelocityInfluence = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseClampPositionLength()
		System.Boolean useClampPositionLength = this.useClampPositionLength
		return useClampPositionLength



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	UnityEngine.Vector3 get_ClampPositionAxisRatio()
		this. = 
		this. = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetClampPositionLength()
		MagicaCloth.BezierParam clampPositionLength = this.clampPositionLength
		return clampPositionLength



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_ClampPositionVelocityInfluence()

		if (this.useClampPositionLength != False)
		    System.Single clampPositionVelocityInfluence = this.clampPositionVelocityInfluence
		    return clampPositionVelocityInfluence
		endif
        
		return constant2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetClampRotationAngle(System.Boolean sw, System.Single sval, System.Single eval, System.Single influence)
		MagicaCloth.BezierParam clampRotationAngle = this.clampRotationAngle
		this.useClampRotation = sw
		clampRotationAngle.startValue = sval
		clampRotationAngle.endValue = eval
		clampRotationAngle.useEndValue = True
		clampRotationAngle.curveValue = 0
		clampRotationAngle.useCurveValue = False
		this.clampRotationVelocityInfluence = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseClampRotation()
		System.Boolean useClampRotation = this.useClampRotation
		return useClampRotation



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetClampRotationAngle()
		MagicaCloth.BezierParam clampRotationAngle = this.clampRotationAngle
		return clampRotationAngle



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_ClampRotationVelocityInfluence()

		if (this.useClampRotation != False)
		    System.Single clampRotationVelocityInfluence = this.clampRotationVelocityInfluence
		    return clampRotationVelocityInfluence
		endif
        
		return constant2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_ClampRotationVelocityLimit()

		if (this.useClampRotation != False)
		    System.Single clampRotationVelocityLimit = this.clampRotationVelocityLimit
		    return clampRotationVelocityLimit
		endif
        
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetRestoreDistance(System.Single influence, System.Single structStiffness)
		MagicaCloth.BezierParam structDistanceStiffness = this.structDistanceStiffness
		this.restoreDistanceVelocityInfluence = influence
		structDistanceStiffness.startValue = structStiffness
		structDistanceStiffness.endValue = structStiffness
		structDistanceStiffness.useEndValue = False
		structDistanceStiffness.curveValue = 0
		structDistanceStiffness.useCurveValue = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_RestoreDistanceVelocityInfluence()
		System.Single restoreDistanceVelocityInfluence = this.restoreDistanceVelocityInfluence
		return restoreDistanceVelocityInfluence



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetStructDistanceStiffness()
		MagicaCloth.BezierParam structDistanceStiffness = this.structDistanceStiffness
		return structDistanceStiffness



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseBendDistance()
		System.Boolean useBendDistance = this.useBendDistance
		return useBendDistance



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Int32 get_BendDistanceMaxCount()
		System.Int32 bendDistanceMaxCount = this.bendDistanceMaxCount
		return bendDistanceMaxCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetBendDistanceStiffness()
		MagicaCloth.BezierParam bendDistanceStiffness = this.bendDistanceStiffness
		return bendDistanceStiffness



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseNearDistance()
		System.Boolean useNearDistance = this.useNearDistance
		return useNearDistance



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Int32 get_NearDistanceMaxCount()
		System.Int32 nearDistanceMaxCount = this.nearDistanceMaxCount
		return nearDistanceMaxCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_NearDistanceMaxDepth()
		System.Single nearDistanceMaxDepth = this.nearDistanceMaxDepth
		return nearDistanceMaxDepth



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetNearDistanceLength()
		MagicaCloth.BezierParam nearDistanceLength = this.nearDistanceLength
		return nearDistanceLength



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetNearDistanceStiffness()
		MagicaCloth.BezierParam nearDistanceStiffness = this.nearDistanceStiffness
		return nearDistanceStiffness



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetRestoreRotation(System.Boolean sw, System.Single sval, System.Single eval, System.Single influence)
		MagicaCloth.BezierParam restoreRotation = this.restoreRotation
		this.useRestoreRotation = sw
		restoreRotation.startValue = sval
		restoreRotation.endValue = eval
		restoreRotation.useEndValue = True
		restoreRotation.curveValue = 0
		restoreRotation.useCurveValue = False
		this.restoreRotationVelocityInfluence = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseRestoreRotation()
		System.Boolean useRestoreRotation = this.useRestoreRotation
		return useRestoreRotation



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetRotationPower()
		MagicaCloth.BezierParam restoreRotation = this.restoreRotation
		return restoreRotation



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_RestoreRotationVelocityInfluence()

		if (this.useRestoreRotation != False)
		    System.Single restoreRotationVelocityInfluence = this.restoreRotationVelocityInfluence
		    return restoreRotationVelocityInfluence
		endif
        
		return constant2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetSpring(System.Boolean sw, System.Single power, System.Single r, System.Single sclx, System.Single scly, System.Single sclz, System.Single intensity)
		this.springScaleX = 0
		this.springScaleY = 0
		this.springScaleZ = 0
		this.springIntensity = 0
		this.springPower = power
		this.springRadius = r
		this.useSpring = sw
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetSpringDirectionAtten(System.Single sval, System.Single eval, System.Single cval)
		MagicaCloth.BezierParam springDirectionAtten = this.springDirectionAtten
		springDirectionAtten.startValue = sval
		springDirectionAtten.endValue = eval
		springDirectionAtten.curveValue = cval
		springDirectionAtten.useEndValue = True
		springDirectionAtten.useCurveValue = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetSpringDistanceAtten(System.Single sval, System.Single eval, System.Single cval)
		MagicaCloth.BezierParam springDistanceAtten = this.springDistanceAtten
		springDistanceAtten.startValue = sval
		springDistanceAtten.endValue = eval
		springDistanceAtten.curveValue = cval
		springDistanceAtten.useEndValue = True
		springDistanceAtten.useCurveValue = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseSpring()
		System.Boolean useSpring = this.useSpring
		return useSpring



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single GetSpringPower()

		if (this.useSpring == False)
		    ulong local1 = 0
		    return local1
		endif
        
		System.Single springPower = this.springPower
		return springPower



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_SpringRadius()
		System.Single springRadius = this.springRadius
		return springRadius



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	UnityEngine.Vector3 get_SpringRadiusScale()
		this. = 
		this. = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_SpringIntensity()
		System.Single springIntensity = this.springIntensity
		return springIntensity



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single GetSpringDirectionAtten(System.Single ratio)
		MagicaCloth.BezierParam springDirectionAtten = this.springDirectionAtten

		System.Single single = springDirectionAtten.Evaluate(ratio) //(Single x)
		return single
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single GetSpringDistanceAtten(System.Single ratio)
		MagicaCloth.BezierParam springDistanceAtten = this.springDistanceAtten

		System.Single single = springDistanceAtten.Evaluate(ratio) //(Single x)
		return single
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetAdjustRotation(MagicaCloth.ClothParams/AdjustMode amode, System.Single power)
		this.adjustRotationPower = power
		this.adjustMode = amode
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.ClothParams/AdjustMode get_AdjustRotationMode()
		MagicaCloth.ClothParams/AdjustMode adjustMode = this.adjustMode
		return adjustMode



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	UnityEngine.Vector3 get_AdjustRotationVector()

		UnityEngine.Vector3 one = UnityEngine.Vector3.one
		System.Single single = one.z
		this. = single
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetTriangleBend(System.Boolean sw, System.Single sval, System.Single eval)
		MagicaCloth.BezierParam triangleBend = this.triangleBend
		this.useTriangleBend = sw
		triangleBend.startValue = sval
		triangleBend.endValue = eval
		triangleBend.useEndValue = True
		triangleBend.curveValue = 0
		triangleBend.useCurveValue = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseTriangleBend()
		System.Boolean useTriangleBend = this.useTriangleBend
		return useTriangleBend



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single GetTriangleBendPower(System.Single depth)

		if (this.useTriangleBend == False)
		    ulong local2 = 0
		    return local2
		endif
        
		MagicaCloth.BezierParam triangleBend = this.triangleBend

		System.Single single = triangleBend.Evaluate(depth) //(Single x)
		return single
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetTriangleBendStiffness()
		MagicaCloth.BezierParam triangleBend = this.triangleBend
		return triangleBend



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetVolume(System.Boolean sw, System.Single maxLength, System.Single stiffness, System.Single shear)
		MagicaCloth.BezierParam volumeShearStiffness = this.volumeShearStiffness
		this.maxVolumeLength = maxLength
		this.useVolume = sw
		ulong local6 = 0
		volumeShearStiffness.startValue = stiffness
		volumeShearStiffness.curveValue = local6
		volumeShearStiffness.useCurveValue = local6
		volumeShearStiffness.endValue = stiffness
		volumeShearStiffness.useEndValue = False
		MagicaCloth.BezierParam volumeShearStiffness2 = this.volumeShearStiffness
		volumeShearStiffness2.startValue = 0
		volumeShearStiffness2.endValue = 0
		volumeShearStiffness2.useEndValue = local6
		volumeShearStiffness2.curveValue = local6
		volumeShearStiffness2.useCurveValue = local6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseVolume()
		System.Boolean useVolume = this.useVolume
		return useVolume



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single GetMaxVolumeLength()

		if (this.useVolume == False)
		    ulong local1 = 0
		    return local1
		endif
        
		System.Single maxVolumeLength = this.maxVolumeLength
		return maxVolumeLength



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetVolumeStretchStiffness()
		MagicaCloth.BezierParam volumeStretchStiffness = this.volumeStretchStiffness
		return volumeStretchStiffness



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetVolumeShearStiffness()
		MagicaCloth.BezierParam volumeShearStiffness = this.volumeShearStiffness
		return volumeShearStiffness



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void SetCollision(System.Boolean sw, System.Single dynamicFriction, System.Single staticFriction)
		this.friction = dynamicFriction
		this.staticFriction = staticFriction
		this.useCollision = sw
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseCollision()
		System.Boolean useCollision = this.useCollision
		return useCollision



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_DynamicFriction()
		System.Single friction = this.friction
		return friction



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_StaticFriction()
		System.Single staticFriction = this.staticFriction
		return staticFriction



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UsePenetration()
		System.Boolean usePenetration = this.usePenetration
		return usePenetration



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void set_UsePenetration(System.Boolean value)
		this.usePenetration = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.ClothParams/PenetrationMode GetPenetrationMode()
		MagicaCloth.ClothParams/PenetrationMode penetrationMode = this.penetrationMode
		return penetrationMode



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.ClothParams/PenetrationAxis GetPenetrationAxis()
		MagicaCloth.ClothParams/PenetrationAxis penetrationAxis = this.penetrationAxis
		return penetrationAxis



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Single get_PenetrationMaxDepth()
		System.Single penetrationMaxDepth = this.penetrationMaxDepth
		return penetrationMaxDepth



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetPenetrationConnectDistance()
		MagicaCloth.BezierParam penetrationConnectDistance = this.penetrationConnectDistance
		return penetrationConnectDistance



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetPenetrationRadius()
		MagicaCloth.BezierParam penetrationRadius = this.penetrationRadius
		return penetrationRadius



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	MagicaCloth.BezierParam GetPenetrationDistance()
		MagicaCloth.BezierParam penetrationDistance = this.penetrationDistance
		return penetrationDistance



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseLineAvarageRotation()
		System.Boolean useLineAvarageRotation = this.useLineAvarageRotation
		return useLineAvarageRotation



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Boolean get_UseFixedNonRotation()
		System.Boolean useFixedNonRotation = this.useFixedNonRotation
		return useFixedNonRotation



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothParams
	System.Void .ctor()
		MagicaCloth.BezierParam bezierParam = new MagicaCloth.BezierParam()

		bezierParam..ctor()
		ulong local3 = 0
		bezierParam.startValue = 0.02
		bezierParam.curveValue = local3
		bezierParam.useCurveValue = local3
		bezierParam.endValue = 0.02
		bezierParam.useEndValue = True
		this.radius = bezierParam
		MagicaCloth.BezierParam bezierParam2 = new MagicaCloth.BezierParam()

		bezierParam2..ctor()
		bezierParam2.startValue = 1
		bezierParam2.endValue = 1
		bezierParam2.useEndValue = True
		bezierParam2.curveValue = local3
		bezierParam2.useCurveValue = local3
		this.mass = bezierParam2
		this.useGravity = True
		MagicaCloth.BezierParam bezierParam3 = new MagicaCloth.BezierParam()

		bezierParam3..ctor()
		bezierParam3.startValue = -9.8
		bezierParam3.endValue = -9.8
		bezierParam3.useEndValue = local3
		bezierParam3.curveValue = local3
		bezierParam3.useCurveValue = local3
		this.gravity = bezierParam3
		this.gravityDirection.z = local3
		this.useDrag = True
		MagicaCloth.BezierParam bezierParam4 = new MagicaCloth.BezierParam()

		bezierParam4..ctor()
		bezierParam4.startValue = 0.02
		bezierParam4.endValue = 0.02
		bezierParam4.useEndValue = True
		bezierParam4.curveValue = local3
		bezierParam4.useCurveValue = local3
		this.drag = bezierParam4
		this.useMaxVelocity = True
		MagicaCloth.BezierParam bezierParam5 = new MagicaCloth.BezierParam()

		bezierParam5..ctor()
		bezierParam5.startValue = 3
		bezierParam5.endValue = 3
		bezierParam5.useEndValue = local3
		bezierParam5.curveValue = local3
		bezierParam5.useCurveValue = local3
		this.maxVelocity = bezierParam5
		this.maxMoveSpeed = 10
		this.maxRotationSpeed = 720
		MagicaCloth.BezierParam bezierParam6 = new MagicaCloth.BezierParam()

		bezierParam6..ctor()
		bezierParam6.startValue = 0.5
		bezierParam6.endValue = 0.5
		bezierParam6.useEndValue = local3
		bezierParam6.curveValue = local3
		bezierParam6.useCurveValue = local3
		this.worldMoveInfluence = bezierParam6
		MagicaCloth.BezierParam bezierParam7 = new MagicaCloth.BezierParam()

		bezierParam7..ctor()
		bezierParam7.startValue = 1
		bezierParam7.endValue = 1
		bezierParam7.useEndValue = local3
		bezierParam7.curveValue = local3
		bezierParam7.useCurveValue = local3
		this.worldRotationInfluence = bezierParam7
		this.massInfluence = 0.3
		this.windInfluence = 1
		this.windRandomScale = 0.7
		this.disableDistance = 20
		this.disableFadeDistance = 5
		this.teleportDistance = 0.2
		this.teleportRotation = 45
		this.resetStabilizationTime = 0.1
		this.useClampDistanceRatio = True
		this.clampDistanceMinRatio = 0.7
		this.clampDistanceMaxRatio = 1.1
		this.clampDistanceVelocityInfluence = 0.2
		MagicaCloth.BezierParam bezierParam8 = new MagicaCloth.BezierParam()

		bezierParam8..ctor()
		bezierParam8.startValue = 0.03
		bezierParam8.endValue = 0.2
		bezierParam8.useEndValue = True
		bezierParam8.curveValue = local3
		bezierParam8.useCurveValue = local3
		this.clampPositionLength = bezierParam8
		this.clampPositionRatioX = 1
		this.clampPositionRatioY = 1
		this.clampPositionRatioZ = 1
		this.clampPositionVelocityInfluence = 0.2
		MagicaCloth.BezierParam bezierParam9 = new MagicaCloth.BezierParam()

		bezierParam9..ctor()
		bezierParam9.startValue = 30
		bezierParam9.endValue = 30
		bezierParam9.useEndValue = True
		bezierParam9.curveValue = local3
		bezierParam9.useCurveValue = local3
		this.clampRotationAngle = bezierParam9
		this.clampRotationVelocityLimit = 1
		this.clampRotationVelocityInfluence = 0.2
		this.restoreDistanceVelocityInfluence = 1
		MagicaCloth.BezierParam bezierParam10 = new MagicaCloth.BezierParam()

		bezierParam10..ctor()
		bezierParam10.startValue = 1
		bezierParam10.endValue = 1
		bezierParam10.useEndValue = local3
		bezierParam10.curveValue = local3
		bezierParam10.useCurveValue = local3
		this.structDistanceStiffness = bezierParam10
		this.bendDistanceMaxCount = 2
		MagicaCloth.BezierParam bezierParam11 = new MagicaCloth.BezierParam()

		bezierParam11..ctor()
		bezierParam11.startValue = 0.5
		bezierParam11.endValue = 0.5
		bezierParam11.useEndValue = local3
		bezierParam11.curveValue = local3
		bezierParam11.useCurveValue = local3
		this.bendDistanceStiffness = bezierParam11
		this.nearDistanceMaxCount = 3
		this.nearDistanceMaxDepth = 1
		MagicaCloth.BezierParam bezierParam12 = new MagicaCloth.BezierParam()

		bezierParam12..ctor()
		bezierParam12.startValue = 0.1
		bezierParam12.endValue = 0.1
		bezierParam12.useEndValue = True
		bezierParam12.curveValue = local3
		bezierParam12.useCurveValue = local3
		this.nearDistanceLength = bezierParam12
		MagicaCloth.BezierParam bezierParam13 = new MagicaCloth.BezierParam()

		bezierParam13..ctor()
		bezierParam13.startValue = 0.3
		bezierParam13.endValue = 0.3
		bezierParam13.useEndValue = local3
		bezierParam13.curveValue = local3
		bezierParam13.useCurveValue = local3
		this.nearDistanceStiffness = bezierParam13
		MagicaCloth.BezierParam bezierParam14 = new MagicaCloth.BezierParam()

		bezierParam14..ctor()
		bezierParam14.startValue = 0.3
		bezierParam14.endValue = 0.1
		bezierParam14.useEndValue = True
		bezierParam14.curveValue = local3
		bezierParam14.useCurveValue = local3
		this.restoreRotation = bezierParam14
		this.restoreRotationVelocityInfluence = 0.2
		this.springPower = 0.017
		this.springRadius = 0.1
		this.springScaleX = 1
		this.springScaleY = 1
		this.springScaleZ = 1
		this.springIntensity = 1
		MagicaCloth.BezierParam bezierParam15 = new MagicaCloth.BezierParam()

		bezierParam15..ctor()
		bezierParam15.startValue = 1
		bezierParam15.useEndValue = True
		bezierParam15.curveValue = 0.234
		bezierParam15.useCurveValue = True
		this.springDirectionAtten = bezierParam15
		MagicaCloth.BezierParam bezierParam16 = new MagicaCloth.BezierParam()

		bezierParam16..ctor()
		bezierParam16.startValue = 1
		bezierParam16.useEndValue = True
		bezierParam16.curveValue = 0.395
		bezierParam16.useCurveValue = True
		this.springDistanceAtten = bezierParam16
		this.adjustRotationPower = 5
		MagicaCloth.BezierParam bezierParam17 = new MagicaCloth.BezierParam()

		bezierParam17..ctor()
		bezierParam17.startValue = 0.5
		bezierParam17.endValue = 0.5
		bezierParam17.useEndValue = True
		bezierParam17.curveValue = local3
		bezierParam17.useCurveValue = local3
		this.triangleBend = bezierParam17
		this.maxVolumeLength = 0.1
		MagicaCloth.BezierParam bezierParam18 = new MagicaCloth.BezierParam()

		bezierParam18..ctor()
		bezierParam18.startValue = 0.5
		bezierParam18.endValue = 0.5
		bezierParam18.useEndValue = True
		bezierParam18.curveValue = local3
		bezierParam18.useCurveValue = local3
		this.volumeStretchStiffness = bezierParam18
		MagicaCloth.BezierParam bezierParam19 = new MagicaCloth.BezierParam()

		bezierParam19..ctor()
		bezierParam19.startValue = 0.5
		bezierParam19.endValue = 0.5
		bezierParam19.useEndValue = True
		bezierParam19.curveValue = local3
		bezierParam19.useCurveValue = local3
		this.volumeShearStiffness = bezierParam19
		this.friction = 0.1
		this.staticFriction = 0.03
		this.penetrationAxis = 5
		this.penetrationMaxDepth = 1
		MagicaCloth.BezierParam bezierParam20 = new MagicaCloth.BezierParam()

		bezierParam20..ctor()
		bezierParam20.startValue = 0.1
		bezierParam20.endValue = 0.2
		bezierParam20.useEndValue = True
		bezierParam20.curveValue = local3
		bezierParam20.useCurveValue = local3
		this.penetrationConnectDistance = bezierParam20
		MagicaCloth.BezierParam bezierParam21 = new MagicaCloth.BezierParam()

		bezierParam21..ctor()
		bezierParam21.startValue = 0.02
		bezierParam21.endValue = 0.05
		bezierParam21.useEndValue = True
		bezierParam21.curveValue = local3
		bezierParam21.useCurveValue = local3
		this.penetrationDistance = bezierParam21
		MagicaCloth.BezierParam bezierParam22 = new MagicaCloth.BezierParam()

		bezierParam22..ctor()
		bezierParam22.startValue = 0.3
		bezierParam22.endValue = 1
		bezierParam22.useEndValue = True
		bezierParam22.curveValue = local3
		bezierParam22.useCurveValue = local3
		this.penetrationRadius = bezierParam22
		this.useLineAvarageRotation = True
		System.Collections.Generic.HashSet`1<MagicaCloth.ClothParams/ParamType> hashSet = new System.Collections.Generic.HashSet`1<MagicaCloth.ClothParams/ParamType>()

		hashSet..ctor()
		this.changeSet = hashSet

		base..ctor()
		return


