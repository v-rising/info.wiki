Type: ClampPositionConstraint


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampPositionConstraint
	System.Void Create()
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampPositionConstraint/GroupData> fixedNativeList = new MagicaCloth.FixedNativeList`1<MagicaCloth.ClampPositionConstraint/GroupData>()

		fixedNativeList..ctor()
		this.groupList = fixedNativeList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampPositionConstraint
	System.Void Release()
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampPositionConstraint/GroupData> groupList = this.groupList

		groupList.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampPositionConstraint
	System.Int32 AddGroup(System.Int32 teamId, System.Boolean active, MagicaCloth.BezierParam limitLength, Unity.Mathematics.float3 axisRatio, System.Single velocityInfluence)
		ulong local6 = 0

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList

		T item = .Item

		.Setup(limitLength) //(BezierParam bezier)
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampPositionConstraint/GroupData> groupList = this.groupList

		System.Int32 int32 = groupList.Add()
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampPositionConstraint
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
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampPositionConstraint/GroupData> groupList = this.groupList

		groupList.Remove()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampPositionConstraint
	System.Void ChangeParam(System.Int32 teamId, System.Boolean active, MagicaCloth.BezierParam limitLength, Unity.Mathematics.float3 axisRatio, System.Single velocityInfluence)
		ulong local6 = 0

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList

		MagicaCloth.MagicaPhysicsManager item = instance.Item
		System.IntPtr m_CachedPtr = item.m_CachedPtr
		instance. = constant13
		MagicaCloth.PhysicsManagerParticleData particle = item.particle
		instance. = m_CachedPtr
		MagicaCloth.PhysicsManagerMeshData mesh = item.mesh
		instance. = particle
		MagicaCloth.PhysicsManagerWindData wind = item.wind
		instance. = mesh
		MagicaCloth.PhysicsManagerCompute compute = item.compute
		instance. = wind
		MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate = item.OnPostUpdate
		instance. = compute
		instance. = onPostUpdate
		  = item.
		instance. = onPostUpdate
		System.IntPtr m_CachedPtr2 = item.m_CachedPtr
		instance. = constant14
		MagicaCloth.PhysicsManagerParticleData particle2 = item.particle
		instance.m_CachedPtr = m_CachedPtr2
		MagicaCloth.PhysicsManagerMeshData mesh2 = item.mesh
		instance.particle = particle2
		MagicaCloth.PhysicsManagerWindData wind2 = item.wind
		instance.mesh = mesh2
		MagicaCloth.PhysicsManagerCompute compute2 = item.compute
		MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate2 = item.OnPostUpdate
		instance.wind = wind2
		instance.compute = compute2
		instance.OnPostUpdate = onPostUpdate2
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampPositionConstraint/GroupData> groupList = this.groupList

		T item2 = .Item
		  = .

		.Setup(limitLength) //(BezierParam bezier)
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampPositionConstraint/GroupData> groupList2 = this.groupList
		  = active.

		groupList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampPositionConstraint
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
		    MagicaCloth.FixedChunkNativeArray`1<System.Single> depthList = particle3.depthList
		    Unity.Collections.NativeArray`1<T> nativeArray04 = depthList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle4 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> basePosList = particle4.basePosList
		    Unity.Collections.NativeArray`1<T> nativeArray05 = basePosList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle5 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> baseRotList = particle5.baseRotList
		    Unity.Collections.NativeArray`1<T> nativeArray06 = baseRotList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle6 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Single> frictionList = particle6.frictionList
		    Unity.Collections.NativeArray`1<T> nativeArray07 = frictionList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle7 = .Particle

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> inNextPosList = particle7.InNextPosList
		    Unity.Collections.NativeArray`1<T> nativeArray08 = inNextPosList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle8 = particle7.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = particle8.posList
		    Unity.Collections.NativeArray`1<T> nativeArray09 = posList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle9 = particle7.Particle

		    System.Int32 length = particle9.Length

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.ClampPositionConstraint/ClampPositionJob>()
		    this. = constant53
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampPositionConstraint
	System.Void .ctor()

		base..ctor()
		return


