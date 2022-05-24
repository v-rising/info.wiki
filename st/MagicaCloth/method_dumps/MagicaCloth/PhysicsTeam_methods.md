Type: PhysicsTeam


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Int32 GetDataHash()
		MagicaCloth.PhysicsTeamData teamData = this.teamData
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> colliderList = teamData.colliderList

		System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash<MagicaCloth.ColliderComponent>(colliderList) //(List`1 data)
		return dataHash
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Int32 get_TeamId()
		System.Int32 teamId = this.teamId
		return teamId



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	MagicaCloth.PhysicsTeamData get_TeamData()
		MagicaCloth.PhysicsTeamData teamData = this.teamData
		return teamData



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	MagicaCloth.ChunkData get_ParticleChunk()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Void set_InfluenceTarget(UnityEngine.Transform value)
		this.influenceTarget = value



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	UnityEngine.Transform get_InfluenceTarget()
		UnityEngine.Transform influenceTarget = this.influenceTarget
		return influenceTarget



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Single get_UserBlendWeight()
		System.Single userBlendWeight = this.userBlendWeight
		return userBlendWeight



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Void set_UserBlendWeight(System.Single value)

		System.Single single = UnityEngine.Mathf.Clamp01(value) //(Single value)
		this.userBlendWeight = single
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	MagicaCloth.PhysicsTeam/TeamUpdateMode get_UpdateMode()
		MagicaCloth.PhysicsTeam/TeamUpdateMode updateMode = this.updateMode
		return updateMode



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Void set_UpdateMode(MagicaCloth.PhysicsTeam/TeamUpdateMode value)
		this.updateMode = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	MagicaCloth.PhysicsTeam/TeamCullingMode get_CullingMode()
		MagicaCloth.PhysicsTeam/TeamCullingMode cullingMode = this.cullingMode
		return cullingMode



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Void set_CullingMode(MagicaCloth.PhysicsTeam/TeamCullingMode value)
		this.cullingMode = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Void OnInit()

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		ulong local5 = 0

		System.Int32 int32 = team.CreateTeam(this, local5) //(PhysicsTeam team, UInt32 flag)
		MagicaCloth.PhysicsTeamData teamData = this.teamData
		this.teamId = int32

		teamData.Init(int32) //(Int32 teamId)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Void OnDispose()
		System.Int32 teamId = this.teamId
		MagicaCloth.PhysicsTeamData teamData = this.teamData

		teamData.Dispose(teamId) //(Int32 teamId)

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    System.Int32 teamId2 = this.teamId
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList

		    teamDataList.Remove(teamId2) //(Int32 index)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamMassList = team.teamMassList

		    teamMassList.Remove(teamId2) //(Int32 index)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamGravityList = team.teamGravityList

		    teamGravityList.Remove(teamId2) //(Int32 index)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamDragList = team.teamDragList

		    teamDragList.Remove(teamId2) //(Int32 index)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam> teamMaxVelocityList = team.teamMaxVelocityList

		    teamMaxVelocityList.Remove(teamId2) //(Int32 index)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence> teamWorldInfluenceList = team.teamWorldInfluenceList

		    teamWorldInfluenceList.Remove(teamId2) //(Int32 index)
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam> teamComponentDict = team.teamComponentDict

		    System.Boolean boolean = teamComponentDict.Remove(teamId2) //(TKey key)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Void OnActive()

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		System.Int32 teamId = this.teamId

		team.SetFlag(teamId, 1, True) //(Int32 teamId, UInt32 flag, Boolean sw)

		team.SetFlag(teamId, 0x20000, True) //(Int32 teamId, UInt32 flag, Boolean sw)

		team.SetFlag(teamId, 0x10000, True) //(Int32 teamId, UInt32 flag, Boolean sw)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Void OnInactive()

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		    System.Int32 teamId = this.teamId
		    ulong local7 = 0

		    team.SetEnable(teamId, local7) //(Int32 teamId, Boolean sw)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Boolean IsActive()

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance == False)
		    return isInstance
		endif
        

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		ulong local3 = 0

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		System.Int32 teamId = this.teamId
		ulong local6 = 0
		return local6

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		return item
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Boolean IsValid()

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance == False)
		    return isInstance
		endif
        

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		System.Int32 teamId = this.teamId
		return teamId
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	MagicaCloth.ChunkData CreateParticle(System.Int32 team, System.Int32 count, System.Func`2<System.Int32,System.UInt32> funcFlag, System.Func`2<System.Int32,Unity.Mathematics.float3> funcWpos, System.Func`2<System.Int32,Unity.Mathematics.quaternion> funcWrot, System.Func`2<System.Int32,System.Single> funcDepth, System.Func`2<System.Int32,Unity.Mathematics.float3> funcRadius, System.Func`2<System.Int32,Unity.Mathematics.float3> funcTargetLocalPos)

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerParticleData particle = instance.Particle

		MagicaCloth.ChunkData chunkData = .CreateParticle()
		team. = constant15
		this. = constant15
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Void RemoveAllParticle()

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerParticleData particle = instance.Particle
		MagicaCloth.ChunkData particleChunk = this.particleChunk

		particle.RemoveParticle(particleChunk) //(ChunkData c)

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Void EnableParticle(System.Func`2<System.Int32,UnityEngine.Transform> funcTarget, System.Func`2<System.Int32,Unity.Mathematics.float3> funcLpos, System.Func`2<System.Int32,Unity.Mathematics.quaternion> funcLrot)

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerParticleData particle = instance.Particle
		MagicaCloth.ChunkData particleChunk = this.particleChunk

		particle.SetEnable(particleChunk, True, funcTarget, funcLpos, funcLrot) //(ChunkData c, Boolean sw, Func`2 funcTarget, Func`2 funcLpos, Func`2 funcLrot)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Void DisableParticle(System.Func`2<System.Int32,UnityEngine.Transform> funcTarget, System.Func`2<System.Int32,Unity.Mathematics.float3> funcLpos, System.Func`2<System.Int32,Unity.Mathematics.quaternion> funcLrot)

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerParticleData particle = instance.Particle
		    MagicaCloth.ChunkData particleChunk = this.particleChunk
		    ulong local10 = 0

		    particle.SetEnable(particleChunk, local10, funcTarget, funcLpos, funcLrot) //(ChunkData c, Boolean sw, Func`2 funcTarget, Func`2 funcLpos, Func`2 funcLrot)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	MagicaCloth.Define/Error VerifyData()

		MagicaCloth.Define/Error error = base.VerifyData()
		return error



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeam
	System.Void .ctor()
		MagicaCloth.PhysicsTeamData physicsTeamData = new MagicaCloth.PhysicsTeamData()
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> list = new System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>()

		list..ctor()
		physicsTeamData.colliderList = list
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> list2 = new System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>()

		list2..ctor()
		physicsTeamData.penetrationIgnoreColliderList = list2
		physicsTeamData.mergeAvatarCollider = True
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> list3 = new System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>()

		list3..ctor()
		physicsTeamData.addColliderList = list3

		physicsTeamData..ctor()
		this.teamData = physicsTeamData
		this.userBlendWeight = 1
		this.teamId = 4294967295

		base..ctor()
		return


