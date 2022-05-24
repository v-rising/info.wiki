Type: ClampDistanceConstraint


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampDistanceConstraint
	System.Void Create()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistanceConstraint/ClampDistanceData> fixedChunkNativeArray = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistanceConstraint/ClampDistanceData>()

		fixedChunkNativeArray..ctor()
		this.dataList = fixedChunkNativeArray
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> fixedChunkNativeArray2 = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>()

		fixedChunkNativeArray2..ctor()
		this.refDataList = fixedChunkNativeArray2
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistanceConstraint/GroupData> fixedNativeList = new MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistanceConstraint/GroupData>()

		fixedNativeList..ctor()
		this.groupList = fixedNativeList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampDistanceConstraint
	System.Void Release()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistanceConstraint/ClampDistanceData> dataList = this.dataList

		dataList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList = this.refDataList

		refDataList.Dispose()
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistanceConstraint/GroupData> groupList = this.groupList

		groupList.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampDistanceConstraint
	System.Int32 AddGroup(System.Int32 teamId, System.Boolean active, System.Single minRatio, System.Single maxRatio, System.Single velocityInfluence, MagicaCloth.ClampDistanceConstraint/ClampDistanceData[] dataArray, MagicaCloth.ReferenceDataIndex[] refDataArray)

		if ( != 0)

		    if ( != 0)

		        if ( != 0)

		            if ( != 0)

		                MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                MagicaCloth.PhysicsManagerTeamData team = instance.Team
		                MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistanceConstraint/ClampDistanceData> dataList = this.dataList

		                MagicaCloth.ChunkData chunkData = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList = this.refDataList

		                MagicaCloth.ChunkData chunkData2 = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistanceConstraint/ClampDistanceData> dataList2 = this.dataList
		                Unity.Collections.NativeArray`1<T> nativeArray0 = dataList2.nativeArray0

		                MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.ClampDistanceConstraint/ClampDistanceData, MagicaCloth.ClampDistanceConstraint/ClampDistanceData>()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList2 = this.refDataList
		                Unity.Collections.NativeArray`1<T> nativeArray02 = refDataList2.nativeArray0

		                MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.ReferenceDataIndex, MagicaCloth.ReferenceDataIndex>()
		                MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistanceConstraint/GroupData> groupList = this.groupList

		                System.Int32 int32 = groupList.Add()
		            else
		            endif
                    
		            return -1
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampDistanceConstraint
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
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistanceConstraint/GroupData> groupList = this.groupList

		T item2 = .Item
		  = .
		  = .
		  = .
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistanceConstraint/ClampDistanceData> dataList = this.dataList

		dataList.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList = this.refDataList

		refDataList.RemoveChunk()
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistanceConstraint/GroupData> groupList2 = this.groupList

		groupList2.Remove(teamId) //(Int32 index)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampDistanceConstraint
	System.Void ChangeParam(System.Int32 teamId, System.Boolean active, System.Single minRatio, System.Single maxRatio, System.Single velocityInfluence)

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
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistanceConstraint/GroupData> groupList = this.groupList

		T item2 = .Item
		  = .
		  = .
		  = .
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistanceConstraint/GroupData> groupList2 = this.groupList

		groupList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampDistanceConstraint
	Unity.Jobs.JobHandle SolverConstraint(System.Int32 runCount, System.Single dtime, System.Single updatePower, System.Int32 iteration, Unity.Jobs.JobHandle jobHandle)
		  = runCount.

		System.Int32 count = .Count

		if (count != 0)
		    ulong local7 = 0
		      = runCount.
		      = local7.
		      = runCount.
		      = local7.
		      = runCount.
		      = local7.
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
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle3 = .Particle

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> inNextPosList = particle3.InNextPosList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle4 = particle3.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = particle4.posList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle5 = particle3.Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Single> frictionList = particle5.frictionList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle6 = particle3.Particle

		    System.Int32 length = particle6.Length

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.ClampDistanceConstraint/ClampDistanceJob>()
		    this. = constant48
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampDistanceConstraint
	System.Void .ctor()

		base..ctor()
		return


