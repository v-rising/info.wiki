Type: BaseCloth


	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void ResetCloth()
		MagicaCloth.ClothParams clothParams = this.clothParams
		MagicaCloth.ClothParams/TeleportMode teleportMode = clothParams.teleportMode

		this.ResetClothInternal(teleportMode, -1) //(TeleportMode teleportMode, Single resetStabilizationTime)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void ResetCloth(System.Single resetStabilizationTime)
		MagicaCloth.ClothParams clothParams = this.clothParams
		MagicaCloth.ClothParams/TeleportMode teleportMode = clothParams.teleportMode
		ulong local5 = 0

		System.Single single = UnityEngine.Mathf.Max(resetStabilizationTime, local5) //(Single a, Single b)
		System.Int32 local8 = teleportMode.value__

		this.ResetClothInternal()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void ResetCloth(MagicaCloth.ClothParams/TeleportMode teleportMode, System.Single resetStabilizationTime)

		this.ResetClothInternal(teleportMode, resetStabilizationTime) //(TeleportMode teleportMode, Single resetStabilizationTime)
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void SetTimeScale(System.Single timeScale)

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    System.Int32 teamId = this.teamId

		    System.Single single = UnityEngine.Mathf.Clamp01(timeScale) //(Single value)

		    team.SetTimeScale(teamId, single) //(Int32 teamId, Single timeScale)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Single GetTimeScale()

		System.Boolean isValid = base.IsValid()

		if (isValid == False)
		    return constant5
		endif
        

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		System.Int32 teamId = this.teamId

		System.Single timeScale = team.GetTimeScale(teamId) //(Int32 teamId)
		return timeScale
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void AddForce(UnityEngine.Vector3 force, MagicaCloth.PhysicsManagerTeamData/ForceMode mode)
		System.Int32 local3 = mode.value__

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    System.Boolean isActive = base.IsActive()

		    if (isActive != False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerTeamData team = instance.Team
		        System.Single single = force.z

		        [instruction error - managed method being called is null]
		          = team.

		        team.SetImpactForce()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Single get_BlendWeight()
		System.Single userBlendWeight = this.userBlendWeight
		return userBlendWeight



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_BlendWeight(System.Single value)

		base.UserBlendWeight = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void AddCollider(MagicaCloth.ColliderComponent collider)

		base.Init()

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    System.Boolean boolean = UnityEngine.Object.op_Implicit(collider) //(Object exists)

		    if (boolean != False)

		        MagicaCloth.ChunkData chunkData = .CreateColliderParticle()

		        if (chunkData > 0)
		            MagicaCloth.PhysicsTeamData teamData = this.teamData

		            teamData.AddCollider(collider) //(ColliderComponent collider)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void RemoveCollider(MagicaCloth.ColliderComponent collider)

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    System.Boolean boolean = UnityEngine.Object.op_Implicit(collider) //(Object exists)

		    if (boolean != False)
		        System.Int32 teamId = this.teamId

		        collider.RemoveColliderParticle(teamId) //(Int32 teamId)
		        MagicaCloth.PhysicsTeamData teamData = this.teamData

		        teamData.RemoveCollider(collider) //(ColliderComponent collider)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void SetUpdateMode(MagicaCloth.PhysicsTeam/TeamUpdateMode updateMode)
		this.updateMode = updateMode
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void SetCullingMode(MagicaCloth.PhysicsTeam/TeamCullingMode cullingMode)
		this.cullingMode = cullingMode
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void Radius_SetRadius(System.Single startVal, System.Single endVal, System.Single curveVal)
		MagicaCloth.ClothParams clothParams = this.clothParams
		MagicaCloth.BezierParam radius = clothParams.radius

		System.Single single = UnityEngine.Mathf.Max(startVal, 0.0010000000474974513) //(Single a, Single b)
		startVal = single
		single = endVal

		System.Single single2 = UnityEngine.Mathf.Max(single, 0.0010000000474974513) //(Single a, Single b)
		ulong local10 = 0
		endVal = single2

		MagicaCloth.BezierParam bezierParam = radius.AutoSetup(startVal, endVal, curveVal) //(Single startVal, Single endVal, Single curveVal)

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		if (get_Instance > 0)
		    MagicaCloth.ChunkData particleChunk = this.particleChunk
		    particleChunk += local10

		    MagicaCloth.PhysicsManagerParticleData particle = instance.Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Single> depthList = particle.depthList
		    System.Int32 local18 = particleChunk.chunkNo

		    System.Single item = depthList.Item
		    startVal = item

		    System.Single single3 = bezierParam.Evaluate(startVal) //(Single x)

		    MagicaCloth.PhysicsManagerParticleData particle2 = instance.Particle
		    System.Int32 local25 = particleChunk.chunkNo

		    particle2.SetRadius()
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void Mass_SetMass(System.Single startVal, System.Single endVal, System.Single curveVal)
		MagicaCloth.ClothParams clothParams = this.clothParams
		MagicaCloth.BezierParam mass = clothParams.mass

		System.Single single = UnityEngine.Mathf.Max(startVal, 1) //(Single a, Single b)
		startVal = single
		single = endVal

		System.Single single2 = UnityEngine.Mathf.Max(single, 1) //(Single a, Single b)
		endVal = single2

		MagicaCloth.BezierParam bezierParam = mass.AutoSetup(startVal, endVal, curveVal) //(Single startVal, Single endVal, Single curveVal)

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    System.Int32 teamId = this.teamId

		    team.SetMass(teamId, bezierParam) //(Int32 teamId, BezierParam mass)

		    MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerCompute compute = instance2.Compute
		    MagicaCloth.ClothParams clothParams2 = this.clothParams
		    MagicaCloth.RestoreDistanceConstraint RestoreDistance = compute.<RestoreDistance>k__BackingField
		    MagicaCloth.BezierParam nearDistanceStiffness = clothParams2.nearDistanceStiffness
		    System.Single restoreDistanceVelocityInfluence = clothParams2.restoreDistanceVelocityInfluence
		    System.Int32 teamId2 = this.teamId
		    System.Boolean useNearDistance = clothParams2.useNearDistance
		    MagicaCloth.BezierParam bendDistanceStiffness = clothParams2.bendDistanceStiffness
		    System.Boolean useBendDistance = clothParams2.useBendDistance
		    MagicaCloth.BezierParam structDistanceStiffness = clothParams2.structDistanceStiffness
		    MagicaCloth.BezierParam mass2 = clothParams2.mass

		    RestoreDistance.ChangeParam(teamId2, mass2, restoreDistanceVelocityInfluence, structDistanceStiffness, useBendDistance, bendDistanceStiffness, useNearDistance, nearDistanceStiffness) //(Int32 teamId, BezierParam mass, Single velocityInfluence, BezierParam structStiffness, Boolean useBend, BezierParam bendStiffness, Boolean useNear, BezierParam nearStiffness)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void Gravity_SetGravity(System.Single startVal, System.Single endVal, System.Single curveVal)
		MagicaCloth.ClothParams clothParams = this.clothParams
		ulong local5 = 0

		if (clothParams.useGravity == local5)
		    MagicaCloth.BezierParam bezierParam = new MagicaCloth.BezierParam()

		    bezierParam..ctor()
		    bezierParam.startValue = local5
		    bezierParam.useEndValue = local5
		    bezierParam.curveValue = local5
		    bezierParam.useCurveValue = local5
		else
		    MagicaCloth.BezierParam gravity = clothParams.gravity
		endif
        

		MagicaCloth.BezierParam bezierParam2 = gravity.AutoSetup(startVal, endVal, curveVal) //(Single startVal, Single endVal, Single curveVal)

		System.Boolean isValid = base.IsValid()

		if (isValid == False)
            goto INSN_183C5AD15
        endif

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		System.Int32 teamId = this.teamId

		team.SetGravity(teamId, bezierParam2) //(Int32 teamId, BezierParam gravity)

		INSN_183C5AD15:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	UnityEngine.Vector3 get_Gravity_GravityDirection()
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_Gravity_GravityDirection(UnityEngine.Vector3 value)
		MagicaCloth.ClothParams clothParams = this.clothParams
		System.Single single = value.z
		clothParams.gravityDirection.z = single

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    System.Single single2 = value.z

		    [instruction error - managed method being called is null]
		      = team.

		    team.SetGravityDirection()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void Drag_SetDrag(System.Single startVal, System.Single endVal, System.Single curveVal)
		MagicaCloth.ClothParams clothParams = this.clothParams
		ulong local5 = 0

		if (clothParams.useDrag == local5)
		    MagicaCloth.BezierParam bezierParam = new MagicaCloth.BezierParam()

		    bezierParam..ctor()
		    bezierParam.startValue = local5
		    bezierParam.useEndValue = local5
		    bezierParam.curveValue = local5
		    bezierParam.useCurveValue = local5
		else
		    MagicaCloth.BezierParam drag = clothParams.drag
		endif
        

		MagicaCloth.BezierParam bezierParam2 = drag.AutoSetup(startVal, endVal, curveVal) //(Single startVal, Single endVal, Single curveVal)

		System.Boolean isValid = base.IsValid()

		if (isValid == False)
            goto INSN_183C5A785
        endif

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		System.Int32 teamId = this.teamId

		team.SetDrag(teamId, bezierParam2) //(Int32 teamId, BezierParam drag)

		INSN_183C5A785:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Boolean get_DistanceDisable_Active()
		MagicaCloth.ClothParams clothParams = this.clothParams
		System.Boolean useDistanceDisable = clothParams.useDistanceDisable
		return useDistanceDisable
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_DistanceDisable_Active(System.Boolean value)
		MagicaCloth.ClothParams clothParams = this.clothParams
		clothParams.useDistanceDisable = value
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	UnityEngine.Transform get_DistanceDisable_ReferenceObject()
		MagicaCloth.ClothParams clothParams = this.clothParams
		UnityEngine.Transform disableReferenceObject = clothParams.disableReferenceObject
		return disableReferenceObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_DistanceDisable_ReferenceObject(UnityEngine.Transform value)
		MagicaCloth.ClothParams clothParams = this.clothParams
		clothParams.disableReferenceObject = value
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Single get_DistanceDisable_Distance()
		MagicaCloth.ClothParams clothParams = this.clothParams
		System.Single disableDistance = clothParams.disableDistance
		return disableDistance
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_DistanceDisable_Distance(System.Single value)
		MagicaCloth.ClothParams clothParams = this.clothParams
		ulong local3 = 0

		System.Single single = UnityEngine.Mathf.Max(value, local3) //(Single a, Single b)
		clothParams.disableDistance = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Single get_DistanceDisable_FadeDistance()
		MagicaCloth.ClothParams clothParams = this.clothParams
		System.Single disableFadeDistance = clothParams.disableFadeDistance
		return disableFadeDistance
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_DistanceDisable_FadeDistance(System.Single value)
		MagicaCloth.ClothParams clothParams = this.clothParams
		ulong local3 = 0

		System.Single single = UnityEngine.Mathf.Max(value, local3) //(Single a, Single b)
		clothParams.disableFadeDistance = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Single get_ExternalForce_MassInfluence()
		MagicaCloth.ClothParams clothParams = this.clothParams
		System.Single massInfluence = clothParams.massInfluence
		return massInfluence
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_ExternalForce_MassInfluence(System.Single value)
		MagicaCloth.ClothParams clothParams = this.clothParams
		clothParams.massInfluence = value

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    MagicaCloth.ClothParams clothParams2 = this.clothParams
		    System.Single windRandomScale = clothParams2.windRandomScale
		    System.Single windInfluence = clothParams2.windInfluence
		    System.Single massInfluence = clothParams2.massInfluence
		    System.Int32 teamId = this.teamId

		    team.SetExternalForce(teamId, massInfluence, windInfluence, windRandomScale) //(Int32 teamId, Single massInfluence, Single windInfluence, Single windRandomScale)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Single get_ExternalForce_WindInfluence()
		MagicaCloth.ClothParams clothParams = this.clothParams
		System.Single windInfluence = clothParams.windInfluence
		return windInfluence
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_ExternalForce_WindInfluence(System.Single value)
		MagicaCloth.ClothParams clothParams = this.clothParams
		clothParams.windInfluence = value

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    MagicaCloth.ClothParams clothParams2 = this.clothParams
		    System.Single windRandomScale = clothParams2.windRandomScale
		    System.Single windInfluence = clothParams2.windInfluence
		    System.Single massInfluence = clothParams2.massInfluence
		    System.Int32 teamId = this.teamId

		    team.SetExternalForce(teamId, massInfluence, windInfluence, windRandomScale) //(Int32 teamId, Single massInfluence, Single windInfluence, Single windRandomScale)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Single get_ExternalForce_WindRandomScale()
		MagicaCloth.ClothParams clothParams = this.clothParams
		System.Single windRandomScale = clothParams.windRandomScale
		return windRandomScale
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_ExternalForce_WindRandomScale(System.Single value)
		MagicaCloth.ClothParams clothParams = this.clothParams
		clothParams.windRandomScale = value

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    MagicaCloth.ClothParams clothParams2 = this.clothParams
		    System.Single windRandomScale = clothParams2.windRandomScale
		    System.Single windInfluence = clothParams2.windInfluence
		    System.Single massInfluence = clothParams2.massInfluence
		    System.Int32 teamId = this.teamId

		    team.SetExternalForce(teamId, massInfluence, windInfluence, windRandomScale) //(Int32 teamId, Single massInfluence, Single windInfluence, Single windRandomScale)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void WorldInfluence_SetMovementInfluence(System.Single startVal, System.Single endVal, System.Single curveVal)
		MagicaCloth.ClothParams clothParams = this.clothParams
		MagicaCloth.BezierParam worldMoveInfluence = clothParams.worldMoveInfluence

		MagicaCloth.BezierParam bezierParam = worldMoveInfluence.AutoSetup(startVal, endVal, curveVal) //(Single startVal, Single endVal, Single curveVal)

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    MagicaCloth.ClothParams clothParams2 = this.clothParams
		    MagicaCloth.BezierParam worldRotationInfluence = clothParams2.worldRotationInfluence
		    System.Single maxRotationSpeed = clothParams2.maxRotationSpeed
		    System.Single maxMoveSpeed = clothParams2.maxMoveSpeed
		    System.Int32 teamId = this.teamId

		    team.SetWorldInfluence(teamId, maxMoveSpeed, maxRotationSpeed, bezierParam, worldRotationInfluence) //(Int32 teamId, Single maxSpeed, Single maxRotationSpeed, BezierParam moveInfluence, BezierParam rotInfluence)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void WorldInfluence_SetRotationInfluence(System.Single startVal, System.Single endVal, System.Single curveVal)
		MagicaCloth.ClothParams clothParams = this.clothParams
		MagicaCloth.BezierParam worldRotationInfluence = clothParams.worldRotationInfluence

		MagicaCloth.BezierParam bezierParam = worldRotationInfluence.AutoSetup(startVal, endVal, curveVal) //(Single startVal, Single endVal, Single curveVal)

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    MagicaCloth.ClothParams clothParams2 = this.clothParams
		    MagicaCloth.BezierParam worldMoveInfluence = clothParams2.worldMoveInfluence
		    System.Single maxRotationSpeed = clothParams2.maxRotationSpeed
		    System.Single maxMoveSpeed = clothParams2.maxMoveSpeed
		    System.Int32 teamId = this.teamId

		    team.SetWorldInfluence(teamId, maxMoveSpeed, maxRotationSpeed, worldMoveInfluence, bezierParam) //(Int32 teamId, Single maxSpeed, Single maxRotationSpeed, BezierParam moveInfluence, BezierParam rotInfluence)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Single get_WorldInfluence_MaxMoveSpeed()
		MagicaCloth.ClothParams clothParams = this.clothParams
		System.Single maxMoveSpeed = clothParams.maxMoveSpeed
		return maxMoveSpeed
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_WorldInfluence_MaxMoveSpeed(System.Single value)
		MagicaCloth.ClothParams clothParams = this.clothParams
		ulong local4 = 0

		System.Single single = UnityEngine.Mathf.Max(value, local4) //(Single a, Single b)
		clothParams.maxMoveSpeed = single

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    MagicaCloth.ClothParams clothParams2 = this.clothParams
		    MagicaCloth.BezierParam worldRotationInfluence = clothParams2.worldRotationInfluence
		    MagicaCloth.BezierParam worldMoveInfluence = clothParams2.worldMoveInfluence
		    System.Single maxRotationSpeed = clothParams2.maxRotationSpeed
		    System.Single maxMoveSpeed = clothParams2.maxMoveSpeed
		    System.Int32 teamId = this.teamId

		    team.SetWorldInfluence(teamId, maxMoveSpeed, maxRotationSpeed, worldMoveInfluence, worldRotationInfluence) //(Int32 teamId, Single maxSpeed, Single maxRotationSpeed, BezierParam moveInfluence, BezierParam rotInfluence)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Boolean get_WorldInfluence_ResetAfterTeleport()
		MagicaCloth.ClothParams clothParams = this.clothParams
		System.Boolean useResetTeleport = clothParams.useResetTeleport
		return useResetTeleport
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_WorldInfluence_ResetAfterTeleport(System.Boolean value)
		MagicaCloth.ClothParams clothParams = this.clothParams
		clothParams.useResetTeleport = value

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    MagicaCloth.ClothParams clothParams2 = this.clothParams
		    MagicaCloth.ClothParams/TeleportMode teleportMode = clothParams2.teleportMode
		    System.Single teleportRotation = clothParams2.teleportRotation
		    System.Single teleportDistance = clothParams2.teleportDistance
		    System.Boolean useResetTeleport = clothParams2.useResetTeleport
		    System.Int32 teamId = this.teamId

		    team.SetAfterTeleport(teamId, useResetTeleport, teleportDistance, teleportRotation, teleportMode) //(Int32 teamId, Boolean resetTeleport, Single teleportDistance, Single teleportRotation, TeleportMode teleportMode)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Single get_WorldInfluence_TeleportDistance()
		MagicaCloth.ClothParams clothParams = this.clothParams
		System.Single teleportDistance = clothParams.teleportDistance
		return teleportDistance
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_WorldInfluence_TeleportDistance(System.Single value)
		MagicaCloth.ClothParams clothParams = this.clothParams
		clothParams.teleportDistance = value

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    MagicaCloth.ClothParams clothParams2 = this.clothParams
		    MagicaCloth.ClothParams/TeleportMode teleportMode = clothParams2.teleportMode
		    System.Single teleportRotation = clothParams2.teleportRotation
		    System.Single teleportDistance = clothParams2.teleportDistance
		    System.Boolean useResetTeleport = clothParams2.useResetTeleport
		    System.Int32 teamId = this.teamId

		    team.SetAfterTeleport(teamId, useResetTeleport, teleportDistance, teleportRotation, teleportMode) //(Int32 teamId, Boolean resetTeleport, Single teleportDistance, Single teleportRotation, TeleportMode teleportMode)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Single get_WorldInfluence_TeleportRotation()
		MagicaCloth.ClothParams clothParams = this.clothParams
		System.Single teleportRotation = clothParams.teleportRotation
		return teleportRotation
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_WorldInfluence_TeleportRotation(System.Single value)
		MagicaCloth.ClothParams clothParams = this.clothParams
		clothParams.teleportRotation = value

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    MagicaCloth.ClothParams clothParams2 = this.clothParams
		    MagicaCloth.ClothParams/TeleportMode teleportMode = clothParams2.teleportMode
		    System.Single teleportRotation = clothParams2.teleportRotation
		    System.Single teleportDistance = clothParams2.teleportDistance
		    System.Boolean useResetTeleport = clothParams2.useResetTeleport
		    System.Int32 teamId = this.teamId

		    team.SetAfterTeleport(teamId, useResetTeleport, teleportDistance, teleportRotation, teleportMode) //(Int32 teamId, Boolean resetTeleport, Single teleportDistance, Single teleportRotation, TeleportMode teleportMode)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	MagicaCloth.ClothParams/TeleportMode get_WorldInfluence_TeleportMode()
		MagicaCloth.ClothParams clothParams = this.clothParams
		MagicaCloth.ClothParams/TeleportMode teleportMode = clothParams.teleportMode
		return teleportMode
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_WorldInfluence_TeleportMode(MagicaCloth.ClothParams/TeleportMode value)
		System.Int32 local2 = value.value__
		MagicaCloth.ClothParams clothParams = this.clothParams
		clothParams.teleportMode = local2

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    MagicaCloth.ClothParams clothParams2 = this.clothParams
		    MagicaCloth.ClothParams/TeleportMode teleportMode = clothParams2.teleportMode
		    System.Single teleportRotation = clothParams2.teleportRotation
		    System.Single teleportDistance = clothParams2.teleportDistance
		    System.Boolean useResetTeleport = clothParams2.useResetTeleport
		    System.Int32 teamId = this.teamId

		    team.SetAfterTeleport(teamId, useResetTeleport, teleportDistance, teleportRotation, teleportMode) //(Int32 teamId, Boolean resetTeleport, Single teleportDistance, Single teleportRotation, TeleportMode teleportMode)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Single get_WorldInfluence_StabilizationTime()
		MagicaCloth.ClothParams clothParams = this.clothParams
		System.Single resetStabilizationTime = clothParams.resetStabilizationTime
		return resetStabilizationTime
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_WorldInfluence_StabilizationTime(System.Single value)
		MagicaCloth.ClothParams clothParams = this.clothParams
		ulong local4 = 0

		System.Single single = UnityEngine.Mathf.Max(value, local4) //(Single a, Single b)
		clothParams.resetStabilizationTime = single

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    MagicaCloth.ClothParams clothParams2 = this.clothParams
		    System.Single resetStabilizationTime = clothParams2.resetStabilizationTime
		    System.Int32 teamId = this.teamId

		    team.SetStabilizationTime(teamId, resetStabilizationTime) //(Int32 teamId, Single resetStabilizationTime)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void WorldInfluence_ReplaceInfluenceTarget(UnityEngine.Transform target)
		MagicaCloth.RuntimeStatus status = this.status

		System.Boolean isActive = status.IsActive

		if (isActive != False)
		    MagicaCloth.ClothSetup setup = this.setup

		    setup.ClothInactive(this) //(PhysicsTeam team)
		endif
        
		MagicaCloth.ClothParams clothParams = this.clothParams
		clothParams.influenceTarget = target

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		System.Int32 teamId = this.teamId

		System.Boolean boolean = UnityEngine.Object.op_Implicit(target) //(Object exists)

		if (boolean != False)
            goto INSN_183C5C748
        endif

		UnityEngine.Transform transform = base.transform

		INSN_183C5C748:

		team.ResetWorldInfluenceTarget(teamId, transform) //(Int32 teamId, Transform target)

		if (isActive == False)
            goto INSN_183C5C788
        endif
		MagicaCloth.ClothSetup setup2 = this.setup
		MagicaCloth.ClothData clothData = this.clothData
		MagicaCloth.ClothParams clothParams2 = this.clothParams

		setup2.ClothActive(this, clothParams2, clothData) //(PhysicsTeam team, ClothParams param, ClothData clothData)

		INSN_183C5C788:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Boolean get_ColliderCollision_Active()
		MagicaCloth.ClothParams clothParams = this.clothParams
		System.Boolean useCollision = clothParams.useCollision
		return useCollision
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_ColliderCollision_Active(System.Boolean value)
		MagicaCloth.ClothParams clothParams = this.clothParams
		System.Single friction = clothParams.friction
		System.Single staticFriction = clothParams.staticFriction
		clothParams.friction = friction
		clothParams.staticFriction = staticFriction
		clothParams.useCollision = value

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerCompute compute = instance.Compute
		    MagicaCloth.ClothParams clothParams2 = this.clothParams
		    MagicaCloth.ColliderCollisionConstraint Collision = compute.<Collision>k__BackingField
		    System.Boolean useCollision = clothParams2.useCollision
		    System.Int32 teamId = this.teamId

		    Collision.ChangeParam(teamId, useCollision) //(Int32 teamId, Boolean useCollision)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Boolean get_Penetration_Active()
		MagicaCloth.ClothParams clothParams = this.clothParams
		System.Boolean usePenetration = clothParams.usePenetration
		return usePenetration
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_Penetration_Active(System.Boolean value)
		MagicaCloth.ClothParams clothParams = this.clothParams
		clothParams.usePenetration = value

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerCompute compute = instance.Compute
		    MagicaCloth.ClothParams clothParams2 = this.clothParams
		    MagicaCloth.PenetrationConstraint Penetration = compute.<Penetration>k__BackingField
		    MagicaCloth.BezierParam penetrationRadius = clothParams2.penetrationRadius
		    MagicaCloth.BezierParam penetrationDistance = clothParams2.penetrationDistance
		    System.Boolean usePenetration = clothParams2.usePenetration
		    System.Int32 teamId = this.teamId

		    Penetration.ChangeParam(teamId, usePenetration, penetrationDistance, penetrationRadius) //(Int32 teamId, Boolean active, BezierParam distance, BezierParam radius)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void Penetration_SetMovingRadius(System.Single startVal, System.Single endVal, System.Single curveVal)
		MagicaCloth.ClothParams clothParams = this.clothParams
		MagicaCloth.BezierParam penetrationRadius = clothParams.penetrationRadius
		ulong local7 = 0

		System.Single single = UnityEngine.Mathf.Max(startVal, local7) //(Single a, Single b)
		startVal = single
		single = endVal
		ulong local10 = 0

		System.Single single2 = UnityEngine.Mathf.Max(single, local10) //(Single a, Single b)
		endVal = single2

		MagicaCloth.BezierParam bezierParam = penetrationRadius.AutoSetup(startVal, endVal, curveVal) //(Single startVal, Single endVal, Single curveVal)

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerCompute compute = instance.Compute
		    MagicaCloth.ClothParams clothParams2 = this.clothParams
		    MagicaCloth.PenetrationConstraint Penetration = compute.<Penetration>k__BackingField
		    MagicaCloth.BezierParam penetrationRadius2 = clothParams2.penetrationRadius
		    MagicaCloth.BezierParam penetrationDistance = clothParams2.penetrationDistance
		    System.Boolean usePenetration = clothParams2.usePenetration
		    System.Int32 teamId = this.teamId

		    Penetration.ChangeParam(teamId, usePenetration, penetrationDistance, penetrationRadius2) //(Int32 teamId, Boolean active, BezierParam distance, BezierParam radius)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Int32 GetDataHash()

		System.Int32 dataHash = base.GetDataHash()
		MagicaCloth.ClothData clothData = this.clothData
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(clothData, local5) //(Object x, Object y)

		if (boolean != False)
		    MagicaCloth.ClothData clothData2 = this.clothData

		    System.Int32 dataHash2 = clothData2.GetDataHash()
		    dataHash += dataHash2
		endif
        
		MagicaCloth.SelectionData clothSelection = this.clothSelection
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(clothSelection, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_183C5AB6C
        endif
		MagicaCloth.SelectionData clothSelection2 = this.clothSelection

		System.Int32 dataHash3 = clothSelection2.GetDataHash()
		dataHash += dataHash3

		INSN_183C5AB6C:
		dataHash3 = dataHash
		return dataHash3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	MagicaCloth.ClothParams get_Params()
		MagicaCloth.ClothParams clothParams = this.clothParams
		return clothParams



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	MagicaCloth.ClothData get_ClothData()
		MagicaCloth.ClothData clothData = this.clothData
		return clothData



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void set_ClothData(MagicaCloth.ClothData value)
		this.clothData = value



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	MagicaCloth.SelectionData get_ClothSelection()
		MagicaCloth.SelectionData clothSelection = this.clothSelection
		return clothSelection



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	MagicaCloth.ClothSetup get_Setup()
		MagicaCloth.ClothSetup setup = this.setup
		return setup



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void Reset()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void OnValidate()
		ulong local1 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying != False)
		    MagicaCloth.ClothSetup setup = this.setup
		    MagicaCloth.ClothParams clothParams = this.clothParams

		    setup.ChangeData(this, clothParams) //(PhysicsTeam team, ClothParams param)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void OnInit()

		base.OnInit()

		System.Boolean isRequiresDeformer = this.IsRequiresDeformer()

		if (isRequiresDeformer != False)

		    MagicaCloth.BaseMeshDeformer deformer = this.GetDeformer()

		    if (deformer != 0)
		        MagicaCloth.CoreComponent parent = deformer.parent
		        MagicaCloth.RuntimeStatus status = this.status
		        MagicaCloth.RuntimeStatus status2 = parent.status

		        status.LinkParentStatus(status2) //(RuntimeStatus parent)

		        parent.Init()
		        MagicaCloth.RuntimeStatus status3 = parent.status

		        System.Boolean isInitError = status3.IsInitError

		        if (isInitError == False)
                    goto INSN_183C5B60A
                endif
		    endif
            
		    MagicaCloth.RuntimeStatus status4 = this.status

		    status4.SetInitError()
		    return
		endif
        

		MagicaCloth.Define/Error error = this.VerifyData()

		if (error == 0)

		    this.ClothInit()

		    this.WorkerInit()

		    this.SetUseVertex(True) //(Boolean sw)
		    MagicaCloth.PhysicsTeam/TeamUpdateMode updateMode = this.updateMode
		    MagicaCloth.PhysicsTeam/TeamCullingMode cullingMode = this.cullingMode
		    this.oldUpdateMode = updateMode
		    this.oldCullingMode = cullingMode

		    if (updateMode != 1)
                goto INSN_183C5B5FF
            endif

		    base.SetUseUnityPhysics()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void OnActive()

		base.OnActive()
		System.Func`2<System.Int32,UnityEngine.Transform> func = new System.Func`2<System.Int32,UnityEngine.Transform>()

		func..ctor(this, MagicaCloth.BaseCloth.UserTransform) //(Object object, IntPtr method)
		System.Func`2<System.Int32,Unity.Mathematics.float3> func2 = new System.Func`2<System.Int32,Unity.Mathematics.float3>()

		func2..ctor(this, MagicaCloth.BaseCloth.UserTransformLocalPosition) //(Object object, IntPtr method)
		System.Func`2<System.Int32,Unity.Mathematics.quaternion> func3 = new System.Func`2<System.Int32,Unity.Mathematics.quaternion>()

		func3..ctor(this, MagicaCloth.BaseCloth.UserTransformLocalRotation) //(Object object, IntPtr method)

		base.EnableParticle(func, func2, func3) //(Func`2 funcTarget, Func`2 funcLpos, Func`2 funcLrot)

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)
		    MagicaCloth.RuntimeStatus status = this.status

		    System.Boolean isInitSuccess = status.IsInitSuccess

		    if (isInitSuccess != False)

		        MagicaCloth.BaseMeshDeformer deformer = this.GetDeformer()

		        if (deformer != 0)

		            deformer.AddUseMesh(this) //(Object parent)
		        endif
                

		        System.Boolean isRequiresDeformer = this.IsRequiresDeformer()
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void OnInactive()

		base.OnInactive()
		System.Func`2<System.Int32,UnityEngine.Transform> func = new System.Func`2<System.Int32,UnityEngine.Transform>()

		func..ctor(this, MagicaCloth.BaseCloth.UserTransform) //(Object object, IntPtr method)
		System.Func`2<System.Int32,Unity.Mathematics.float3> func2 = new System.Func`2<System.Int32,Unity.Mathematics.float3>()

		func2..ctor(this, MagicaCloth.BaseCloth.UserTransformLocalPosition) //(Object object, IntPtr method)
		System.Func`2<System.Int32,Unity.Mathematics.quaternion> func3 = new System.Func`2<System.Int32,Unity.Mathematics.quaternion>()

		func3..ctor(this, MagicaCloth.BaseCloth.UserTransformLocalRotation) //(Object object, IntPtr method)

		base.DisableParticle(func, func2, func3) //(Func`2 funcTarget, Func`2 funcLpos, Func`2 funcLrot)

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)
		    MagicaCloth.RuntimeStatus status = this.status

		    System.Boolean isInitSuccess = status.IsInitSuccess

		    if (isInitSuccess != False)

		        MagicaCloth.BaseMeshDeformer deformer = this.GetDeformer()

		        if (deformer != 0)

		            deformer.RemoveUseMesh(this) //(Object parent)
		        endif
                

		        System.Boolean isRequiresDeformer = this.IsRequiresDeformer()
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void OnDispose()

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    MagicaCloth.BaseMeshDeformer deformer = this.GetDeformer()

		    if (deformer != 0)
		        MagicaCloth.CoreComponent parent = deformer.parent
		        MagicaCloth.RuntimeStatus status = this.status
		        MagicaCloth.RuntimeStatus status2 = parent.status

		        status.UnlinkParentStatus(status2) //(RuntimeStatus parent)
		    endif
            
		    MagicaCloth.RuntimeStatus status3 = this.status

		    System.Boolean isInitSuccess = status3.IsInitSuccess

		    if (isInitSuccess == False)
                goto INSN_183C5B38A
            endif
		    ulong local11 = 0

		    this.SetUseVertex(local11) //(Boolean sw)
		    MagicaCloth.ClothSetup setup = this.setup

		    setup.ClothDispose(this) //(PhysicsTeam team)

		    this.ClothDispose()
		endif
        

		base.OnDispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void UpdateCullingMode(MagicaCloth.CoreComponent caller)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		MagicaCloth.ComponentType componentType = this.GetComponentType()

		if (componentType == 1000)
		    System.Int32 1 = 1
		else

		    MagicaCloth.ComponentType componentType2 = this.GetComponentType()
		    System.Boolean local6 = componentType2 == 1001
		endif
        

		if (local6 == False)
            goto INSN_183C5C1E5
        endif
		System.Collections.Generic.List`1<UnityEngine.Renderer> cullRendererList = this.cullRendererList

		if ( != local3)
            goto INSN_183C5C1E5
        endif
		this.cullingMode = 100

		INSN_183C5C1E5:

		MagicaCloth.BaseMeshDeformer deformer = this.GetDeformer()

		if (deformer == 0)
            goto INSN_183C5C203
        endif

		INSN_183C5C203:
		ulong local10 = 0

		if ( == 100)
            goto INSN_183C5C3AC
        endif

		System.Boolean isActive = base.IsActive()

		if (isActive == False)
            goto INSN_183C5C3AF
        endif

		if (local6 != False)
            goto INSN_183C5C27B
        endif

		System.Boolean boolean = UnityEngine.Object.op_Implicit(local3) //(Object exists)

		if (boolean == False)
            goto INSN_183C5C270
        endif
		  = local3.

		INSN_183C5C270:
		System.Boolean local15 = local3 != 0

		INSN_183C5C27B:
		System.Collections.Generic.List`1<UnityEngine.Renderer> cullRendererList2 = this.cullRendererList

		if ( <= local3)
            goto INSN_183C5C3AC
        endif

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_183C5C340
        endif

		System.Boolean boolean3 = UnityEngine.Object.op_Implicit(local2) //(Object exists)

		if (boolean3 == False)
            goto INSN_183C5C2C1
        endif

		System.Boolean isVisible = local2.isVisible

		if (isVisible == False)
            goto INSN_183C5C2C1
        endif
		local3 += 1

		INSN_183C5C340:
		local3 += 1

		.Dispose()

		if (constant51 != 0)
            goto INSN_183C5C4A1
        endif

		if (local3 == 0)
            goto INSN_183C5C3AC
        endif
		System.Int32 -1 = 4294967295

		if ( == 221)
            goto INSN_183C5C3AF
        endif

		INSN_183C5C3AC:

		INSN_183C5C3AF:

		System.Boolean boolean4 = UnityEngine.Object.op_Implicit(local3) //(Object exists)

		if (boolean4 == False)
            goto INSN_183C5C471
        endif

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality()

		if (boolean5 == False)
            goto INSN_183C5C471
        endif
		  = boolean5.

		if (boolean5 == False)
            goto INSN_183C5C471
        endif
		  = boolean5.

		if (constant50 == 0)
            goto INSN_183C5C471
        endif
		  = boolean5.

		INSN_183C5C471:
		return
		throw new System.NullReferenceException()

		INSN_183C5C4A1:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void OnChangeCalculation()

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		System.Int32 teamId = this.teamId

		System.Boolean isCalculate = base.IsCalculate
		System.Boolean local8 = isCalculate == False

		team.SetFlag(teamId, 256, local8) //(Int32 teamId, UInt32 flag, Boolean sw)

		System.Boolean isCalculate2 = base.IsCalculate

		if (isCalculate2 != False)

		    if ( == 0)
		        ulong local12 = 0

		        this.ResetClothInternal(local12, -1) //(TeleportMode teleportMode, Single resetStabilizationTime)
		    endif
            

		    MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    if (instance2.useDelay == False)
                goto INSN_183C5B26A
            endif

		    MagicaCloth.BaseMeshDeformer deformer = this.GetDeformer()

		    if (deformer == 0)
                goto INSN_183C5B26A
            endif

		    deformer.ResetFuturePrediction()

		    INSN_183C5B26A:

		    MagicaCloth.MagicaPhysicsManager instance3 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    if (instance3.useDelay == False)
                goto INSN_183C5B2AF
            endif

		    MagicaCloth.MagicaPhysicsManager instance4 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team2 = instance4.Team
		    System.Int32 teamId2 = this.teamId

		    team2.ResetFuturePredictionCollidere(teamId2) //(Int32 teamId)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Int32 GetCullRenderListCount()
		System.Collections.Generic.List`1<UnityEngine.Renderer> cullRendererList = this.cullRendererList

		if (cullRendererList != 0)
		    System.Func`2<UnityEngine.Renderer,System.Boolean> <>9__100_0 = MagicaCloth.BaseCloth/<>c.<>9__100_0

		    if (<>9__100_0 == 0)
		        MagicaCloth.BaseCloth/<>c <>c = MagicaCloth.BaseCloth/<>c.<>9
		        System.Func`2<UnityEngine.Renderer,System.Boolean> func = new System.Func`2<UnityEngine.Renderer,System.Boolean>()

		        func..ctor(<>c, {'<GetCullRenderListCount>b__100_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 8
		        MagicaCloth.BaseCloth/<>c.<>9 = func
		    endif
            

		    System.Int32 int32 = System.Linq.Enumerable.Count<UnityEngine.Renderer>(cullRendererList, <>9__100_0) //(IEnumerable`1 source, Func`2 predicate)
		    return int32
		endif
        
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void BaseClothInit()

		System.Boolean isRequiresDeformer = this.IsRequiresDeformer()

		if (isRequiresDeformer != False)

		    MagicaCloth.BaseMeshDeformer deformer = this.GetDeformer()

		    if (deformer != 0)
		        MagicaCloth.CoreComponent parent = deformer.parent
		        MagicaCloth.RuntimeStatus status = this.status
		        MagicaCloth.RuntimeStatus status2 = parent.status

		        status.LinkParentStatus(status2) //(RuntimeStatus parent)

		        parent.Init()
		        MagicaCloth.RuntimeStatus status3 = parent.status

		        System.Boolean isInitError = status3.IsInitError

		        if (isInitError == False)
                    goto INSN_183C5A1C0
                endif
		    endif
            
		    MagicaCloth.RuntimeStatus status4 = this.status

		    status4.SetInitError()
		    return
		endif
        

		MagicaCloth.Define/Error error = this.VerifyData()

		if (error == 0)

		    this.ClothInit()

		    this.WorkerInit()

		    this.SetUseVertex(True) //(Boolean sw)
		    MagicaCloth.PhysicsTeam/TeamUpdateMode updateMode = this.updateMode
		    MagicaCloth.PhysicsTeam/TeamCullingMode cullingMode = this.cullingMode
		    this.oldUpdateMode = updateMode
		    this.oldCullingMode = cullingMode

		    if (updateMode != 1)
                goto INSN_183C5A1B5
            endif

		    base.SetUseUnityPhysics()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void BaseClothDispose()

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    MagicaCloth.BaseMeshDeformer deformer = this.GetDeformer()

		    if (deformer != 0)
		        MagicaCloth.CoreComponent parent = deformer.parent
		        MagicaCloth.RuntimeStatus status = this.status
		        MagicaCloth.RuntimeStatus status2 = parent.status

		        status.UnlinkParentStatus(status2) //(RuntimeStatus parent)
		    endif
            
		    MagicaCloth.RuntimeStatus status3 = this.status

		    System.Boolean isInitSuccess = status3.IsInitSuccess

		    if (isInitSuccess == False)
                goto INSN_183C5A110
            endif
		    ulong local11 = 0

		    this.SetUseVertex(local11) //(Boolean sw)
		    MagicaCloth.ClothSetup setup = this.setup

		    setup.ClothDispose(this) //(PhysicsTeam team)

		    System.Boolean isRequiresDeformer = this.IsRequiresDeformer()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void ClothInit()
		MagicaCloth.ClothSetup setup = this.setup

		MagicaCloth.MeshData meshData = this.GetMeshData()
		MagicaCloth.ClothData clothData = this.clothData
		MagicaCloth.ClothParams clothParams = this.clothParams
		System.Func`2<System.Int32,System.UInt32> func = new System.Func`2<System.Int32,System.UInt32>()

		func..ctor(this, MagicaCloth.BaseCloth.UserFlag) //(Object object, IntPtr method)

		setup.ClothInit(this, meshData, clothData, clothParams, func) //(PhysicsTeam team, MeshData meshData, ClothData clothData, ClothParams param, Func`2 funcUserFlag)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void ClothActive()
		MagicaCloth.ClothSetup setup = this.setup
		MagicaCloth.ClothData clothData = this.clothData
		MagicaCloth.ClothParams clothParams = this.clothParams

		setup.ClothActive(this, clothParams, clothData) //(PhysicsTeam team, ClothParams param, ClothData clothData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void ClothInactive()
		MagicaCloth.ClothSetup setup = this.setup

		setup.ClothInactive(this) //(PhysicsTeam team)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void ClothDispose()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void SetUseMesh(System.Boolean sw)

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)
		    MagicaCloth.RuntimeStatus status = this.status

		    System.Boolean isInitSuccess = status.IsInitSuccess

		    if (isInitSuccess != False)

		        MagicaCloth.BaseMeshDeformer deformer = this.GetDeformer()

		        if (deformer != 0)

		            if (sw != False)
                        goto INSN_183C5BEEF
                    endif

		            deformer.RemoveUseMesh(this) //(Object parent)
		        endif
                
		        return

		        INSN_183C5BEEF:

		        [instruction error - managed method being called is null]
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void SetUseVertex(System.Boolean sw)

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    MagicaCloth.BaseMeshDeformer deformer = this.GetDeformer()

		    if (deformer != 0)

		        this.SetDeformerUseVertex(sw, deformer) //(Boolean sw, BaseMeshDeformer deformer)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void DeformerForEach(System.Action`1<MagicaCloth.BaseMeshDeformer> act)

		MagicaCloth.BaseMeshDeformer deformer = this.GetDeformer()

		if (deformer != 0)

		    act.Invoke(deformer) //(T obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void UpdateBlend()

		if ( > 0)
		    MagicaCloth.ClothSetup setup = this.setup
		    System.Single distanceBlendRatio = setup.distanceBlendRatio
		    System.Single local4 = distanceBlendRatio * this.userBlendWeight

		    System.Single single = UnityEngine.Mathf.Clamp01(local4) //(Single value)

		    if (setup != 0)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerTeamData team = instance.Team
		        System.Int32 teamId = this.teamId

		        team.SetBlendRatio(teamId, single) //(Int32 teamId, Single blendRatio)

		        base.SetUserEnable(teamId) //(Boolean sw)
		        this.oldBlendRatio = single
		    endif
            
		    MagicaCloth.PhysicsTeam/TeamCullingMode oldCullingMode = this.oldCullingMode

		    if ( == oldCullingMode)
                goto INSN_183C5C073
            endif

		    this.UpdateCullingMode(this) //(CoreComponent caller)
		    MagicaCloth.PhysicsTeam/TeamCullingMode cullingMode = this.cullingMode
		    this.oldCullingMode = cullingMode

		    INSN_183C5C073:
		    MagicaCloth.PhysicsTeam/TeamUpdateMode oldUpdateMode = this.oldUpdateMode

		    if ( == oldUpdateMode)
                goto INSN_183C5C0CB
            endif

		    MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team2 = instance2.Team
		    MagicaCloth.PhysicsTeam/TeamUpdateMode updateMode = this.updateMode
		    System.Int32 teamId2 = this.teamId

		    team2.SetUpdateMode(teamId2, updateMode) //(Int32 teamId, TeamUpdateMode updateMode)
		    System.Boolean local21 =  == 1

		    base.SetUseUnityPhysics(local21) //(Boolean sw)
		    MagicaCloth.PhysicsTeam/TeamUpdateMode updateMode2 = this.updateMode
		    this.oldUpdateMode = updateMode2

		    INSN_183C5C0CB:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void ReplaceBone(System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> boneReplaceDict)

		this.Reset()
		MagicaCloth.ClothSetup setup = this.setup
		MagicaCloth.ClothParams clothParams = this.clothParams

		setup.ReplaceBone(this, clothParams, boneReplaceDict) //(PhysicsTeam team, ClothParams param, Dictionary`2 boneReplaceDict)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void ChangeUseUnityPhysics(System.Boolean sw)

		if ( > 0)
		    MagicaCloth.ClothSetup setup = this.setup

		    setup.ChangeUseUnityPhysics(sw) //(Boolean sw)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    System.Int32 teamId = this.teamId

		    team.ChangeUseUnityPhysics(teamId, sw) //(Int32 teamId, Boolean sw)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void CreateVerifyData()

		base.CreateVerifyData()
		MagicaCloth.ClothData clothData = this.clothData
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(clothData, local4) //(Object x, Object y)
		ulong local6 = 0

		if (boolean != False)
		    MagicaCloth.ClothData clothData2 = this.clothData
		else
		endif
        
		this.clothDataHash = local6
		MagicaCloth.ClothData clothData3 = this.clothData
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(clothData3, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_183C5A503
        endif
		MagicaCloth.ClothData clothData4 = this.clothData

		INSN_183C5A503:
		this.clothDataVersion = local6
		MagicaCloth.SelectionData clothSelection = this.clothSelection
		ulong local17 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(clothSelection, local17) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_183C5A555
        endif
		MagicaCloth.SelectionData clothSelection2 = this.clothSelection

		INSN_183C5A555:
		this.clothSelectionHash = local6
		MagicaCloth.SelectionData clothSelection3 = this.clothSelection
		ulong local23 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(clothSelection3, local23) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_183C5A5A3
        endif
		MagicaCloth.SelectionData clothSelection4 = this.clothSelection

		INSN_183C5A5A3:
		this.clothSelectionVersion = local6
		System.Collections.Generic.List`1<System.Int32> clothParamDataHashList = this.clothParamDataHashList

		clothParamDataHashList.Clear()
		MagicaCloth.ClothParams clothParams = this.clothParams

		System.Int32 paramHash = clothParams.GetParamHash(this, local6) //(BaseCloth cloth, ParamType ptype)
		System.Collections.Generic.List`1<System.Int32> clothParamDataHashList2 = this.clothParamDataHashList

		clothParamDataHashList2.Add(paramHash) //(T item)
		local6 += 1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	MagicaCloth.Define/Error VerifyData()

		MagicaCloth.Define/Error error = base.VerifyData()

		if (error == 0)
		    MagicaCloth.ClothData clothData = this.clothData
		    ulong local5 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(clothData, local5) //(Object x, Object y)

		    if (boolean != False)
		        MagicaCloth.ClothData clothData2 = this.clothData

		        MagicaCloth.Define/Error error2 = clothData2.VerifyData()

		        if (error2 != 0)
                    goto INSN_183C5C63E
                endif
		        MagicaCloth.ClothData clothData3 = this.clothData
		        System.Int32 dataHash = clothData3.dataHash

		        if (this.clothDataHash == dataHash)
		            System.Int32 dataVersion = clothData3.dataVersion

		            if (this.clothDataVersion == dataVersion)
                        goto INSN_183C5C59F
                    endif
		            return 302
		        endif
                
		        return 301
		    endif
            
		    MagicaCloth.SelectionData clothSelection = this.clothSelection
		    ulong local14 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(clothSelection, local14) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_183C5C63C
            endif
		    MagicaCloth.SelectionData clothSelection2 = this.clothSelection

		    MagicaCloth.Define/Error error3 = clothSelection2.VerifyData()

		    if (error3 != 0)
                goto INSN_183C5C63E
            endif
		    MagicaCloth.SelectionData clothSelection3 = this.clothSelection
		    System.Int32 dataHash2 = clothSelection3.dataHash

		    if (this.clothSelectionHash != dataHash2)
                goto INSN_183C5C62C
            endif
		    System.Int32 dataVersion2 = clothSelection3.dataVersion

		    if (this.clothSelectionVersion == dataVersion2)
                goto INSN_183C5C63C
            endif
		    return 401

		    INSN_183C5C62C:
		    return 400

		    INSN_183C5C63C:

		    INSN_183C5C63E:
		endif
        
		return error
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Boolean HasChangedParam(MagicaCloth.ClothParams/ParamType ptype)
		System.Int32 local2 = ptype.value__
		System.Collections.Generic.List`1<System.Int32> clothParamDataHashList = this.clothParamDataHashList

		if (local2 < )
		    MagicaCloth.ClothParams clothParams = this.clothParams

		    System.Int32 paramHash = clothParams.GetParamHash()

		    if (paramHash != 0)
		        System.Collections.Generic.List`1<System.Int32> clothParamDataHashList2 = this.clothParamDataHashList
		        ulong local8 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        System.Boolean local10 = "{il2cpp array field local9->}" != paramHash
		        return local10
		    endif
            
		    ulong local11 = 0
		    return local11
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> GetAllShareDataObject()

		System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> allShareDataObject = base.GetAllShareDataObject()
		MagicaCloth.ClothData clothData = this.clothData

		allShareDataObject.Add(clothData) //(T item)
		MagicaCloth.SelectionData clothSelection = this.clothSelection

		allShareDataObject.Add(clothSelection) //(T item)
		return allShareDataObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	MagicaCloth.ShareDataObject DuplicateShareDataObject(MagicaCloth.ShareDataObject source)
		MagicaCloth.ClothData clothData = this.clothData

		System.Boolean boolean = UnityEngine.Object.op_Equality(clothData, source) //(Object x, Object y)

		if (boolean == False)

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(this, source) //(Object x, Object y)

		    if (boolean2 == False)
		    else

		        MagicaCloth.SelectionData selectionData = MagicaCloth.ShareDataObject.Clone<MagicaCloth.SelectionData>()
		        this.clothSelection = selectionData
		    else
		        MagicaCloth.ClothData clothData2 = this.clothData

		        MagicaCloth.ClothData clothData3 = MagicaCloth.ShareDataObject.Clone<MagicaCloth.ClothData>(clothData2) //(T source)
		        this.clothData = clothData3
		        MagicaCloth.ClothData clothData4 = this.clothData
		    endif
            
		    return clothData4



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void ResetClothInternal(MagicaCloth.ClothParams/TeleportMode teleportMode, System.Single resetStabilizationTime)
		System.Int32 local3 = teleportMode.value__

		System.Boolean isValid = base.IsValid()

		if (isValid != False)

		    if (local3 == 0)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerTeamData team = instance.Team
		        System.Int32 teamId = this.teamId
		        ulong local10 = 0

		        team.SetFlag(teamId, 0x10000, True) //(Int32 teamId, UInt32 flag, Boolean sw)

		        MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerTeamData team2 = instance2.Team
		        System.Int32 teamId2 = this.teamId

		        team2.SetFlag(teamId2, 0x20000, True) //(Int32 teamId, UInt32 flag, Boolean sw)

		        MagicaCloth.MagicaPhysicsManager instance3 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerTeamData team3 = instance3.Team
		        System.Int32 teamId3 = this.teamId
		        ulong local19 = 0

		        team3.SetFlag(teamId3, 0x80000, local19) //(Int32 teamId, UInt32 flag, Boolean sw)

		        MagicaCloth.MagicaPhysicsManager instance4 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerTeamData team4 = instance4.Team
		        System.Int32 teamId4 = this.teamId

		        team4.ResetStabilizationTime(teamId4, resetStabilizationTime) //(Int32 teamId, Single resetStabilizationTime)
		    endif
            
		    return
		endif
        

		if (local3 == 1)

		    MagicaCloth.MagicaPhysicsManager instance5 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team5 = instance5.Team
		    System.Int32 teamId5 = this.teamId
		    ulong local29 = 0
		    ulong local30 = 0

		    team5.SetFlag(teamId5, 0x10000, local30) //(Int32 teamId, UInt32 flag, Boolean sw)

		    MagicaCloth.MagicaPhysicsManager instance6 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team6 = instance6.Team
		    System.Int32 teamId6 = this.teamId
		    ulong local35 = 0

		    team6.SetFlag(teamId6, 0x20000, local35) //(Int32 teamId, UInt32 flag, Boolean sw)

		    MagicaCloth.MagicaPhysicsManager instance7 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team7 = instance7.Team
		    System.Int32 teamId7 = this.teamId

		    team7.SetFlag(teamId7, 0x80000, True) //(Int32 teamId, UInt32 flag, Boolean sw)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BaseCloth
	System.Void .ctor()
		MagicaCloth.ClothParams clothParams = new MagicaCloth.ClothParams()

		clothParams..ctor()
		this.clothParams = clothParams
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		this.clothParamDataHashList = list
		System.Collections.Generic.List`1<UnityEngine.Renderer> list2 = new System.Collections.Generic.List`1<UnityEngine.Renderer>()

		list2..ctor()
		this.cullRendererList = list2
		MagicaCloth.ClothSetup clothSetup = new MagicaCloth.ClothSetup()

		clothSetup..ctor()
		this.setup = clothSetup
		this.oldBlendRatio = -1

		base..ctor()
		return


