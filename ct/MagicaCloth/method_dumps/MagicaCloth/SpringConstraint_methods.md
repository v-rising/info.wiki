Type: SpringConstraint


	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringConstraint
	System.Void Create()
		MagicaCloth.FixedNativeList`1<MagicaCloth.SpringConstraint/GroupData> fixedNativeList = new MagicaCloth.FixedNativeList`1<MagicaCloth.SpringConstraint/GroupData>()

		fixedNativeList..ctor()
		this.groupList = fixedNativeList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringConstraint
	System.Void Release()
		MagicaCloth.FixedNativeList`1<MagicaCloth.SpringConstraint/GroupData> groupList = this.groupList

		groupList.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringConstraint
	System.Int32 AddGroup(System.Int32 teamId, System.Boolean active, System.Single spring)

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList

		T item = .Item
		MagicaCloth.FixedNativeList`1<MagicaCloth.SpringConstraint/GroupData> groupList = this.groupList

		System.Int32 int32 = groupList.Add()
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringConstraint
	System.Void RemoveTeam(System.Int32 teamId)

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList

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
		MagicaCloth.FixedNativeList`1<MagicaCloth.SpringConstraint/GroupData> groupList = this.groupList

		groupList.Remove()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringConstraint
	System.Void ChangeParam(System.Int32 teamId, System.Boolean active, System.Single spring)

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList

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
		MagicaCloth.FixedNativeList`1<MagicaCloth.SpringConstraint/GroupData> groupList = this.groupList

		T item2 = .Item
		MagicaCloth.FixedNativeList`1<MagicaCloth.SpringConstraint/GroupData> groupList2 = this.groupList

		groupList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringConstraint
	Unity.Jobs.JobHandle SolverConstraint(System.Int32 runCount, System.Single dtime, System.Single updatePower, System.Int32 iteration, Unity.Jobs.JobHandle jobHandle)
		  = runCount.

		System.Int32 count = .Count

		if (count != 0)
		      = runCount.
		      = count.
		      = runCount.

		    MagicaCloth.PhysicsManagerTeamData team = .Team
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		    Unity.Collections.NativeArray`1<T> nativeArray0 = teamDataList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> teamIdList = particle.teamIdList
		    Unity.Collections.NativeArray`1<T> nativeArray02 = teamIdList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle2 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = particle2.flagList
		    Unity.Collections.NativeArray`1<T> nativeArray03 = flagList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle3 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> basePosList = particle3.basePosList
		    Unity.Collections.NativeArray`1<T> nativeArray04 = basePosList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle4 = .Particle

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> inNextPosList = particle4.InNextPosList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle5 = particle4.Particle

		    System.Int32 length = particle5.Length

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.SpringConstraint/SpringJob>()
		    this. = constant40
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringConstraint
	System.Void .ctor()

		base..ctor()
		return


