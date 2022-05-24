Type: ClampDistance2Constraint


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampDistance2Constraint
	System.Void Create()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistance2Constraint/ClampDistance2Data> fixedChunkNativeArray = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistance2Constraint/ClampDistance2Data>()

		fixedChunkNativeArray..ctor()
		this.dataList = fixedChunkNativeArray
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistance2Constraint/ClampDistance2RootInfo> fixedChunkNativeArray2 = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistance2Constraint/ClampDistance2RootInfo>()

		fixedChunkNativeArray2..ctor()
		this.rootInfoList = fixedChunkNativeArray2
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistance2Constraint/GroupData> fixedNativeList = new MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistance2Constraint/GroupData>()

		fixedNativeList..ctor()
		this.groupList = fixedNativeList
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> fixedChunkNativeArray3 = new MagicaCloth.FixedChunkNativeArray`1<System.Int32>()

		fixedChunkNativeArray3..ctor()
		this.rootTeamList = fixedChunkNativeArray3



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampDistance2Constraint
	System.Void Release()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistance2Constraint/ClampDistance2Data> dataList = this.dataList

		dataList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistance2Constraint/ClampDistance2RootInfo> rootInfoList = this.rootInfoList

		rootInfoList.Dispose()
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistance2Constraint/GroupData> groupList = this.groupList

		groupList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> rootTeamList = this.rootTeamList

		rootTeamList.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampDistance2Constraint
	System.Int32 AddGroup(System.Int32 teamId, System.Boolean active, System.Single minRatio, System.Single maxRatio, System.Single velocityInfluence, MagicaCloth.ClampDistance2Constraint/ClampDistance2Data[] dataArray, MagicaCloth.ClampDistance2Constraint/ClampDistance2RootInfo[] rootInfoArray)

		if ( != 0)

		    if ( != 0)

		        if ( != 0)

		            if ( != 0)

		                MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                MagicaCloth.PhysicsManagerTeamData team = instance.Team
		                MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistance2Constraint/ClampDistance2Data> dataList = this.dataList

		                MagicaCloth.ChunkData chunkData = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistance2Constraint/ClampDistance2RootInfo> rootInfoList = this.rootInfoList

		                MagicaCloth.ChunkData chunkData2 = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistance2Constraint/ClampDistance2Data> dataList2 = this.dataList
		                Unity.Collections.NativeArray`1<T> nativeArray0 = dataList2.nativeArray0

		                MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.ClampDistance2Constraint/ClampDistance2Data, MagicaCloth.ClampDistance2Constraint/ClampDistance2Data>()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistance2Constraint/ClampDistance2RootInfo> rootInfoList2 = this.rootInfoList
		                Unity.Collections.NativeArray`1<T> nativeArray02 = rootInfoList2.nativeArray0

		                MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.ClampDistance2Constraint/ClampDistance2RootInfo, MagicaCloth.ClampDistance2Constraint/ClampDistance2RootInfo>()
		                MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistance2Constraint/GroupData> groupList = this.groupList

		                System.Int32 int32 = groupList.Add()
		                MagicaCloth.FixedChunkNativeArray`1<System.Int32> rootTeamList = this.rootTeamList

		                MagicaCloth.ChunkData chunkData3 = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<System.Int32> rootTeamList2 = this.rootTeamList

		                rootTeamList2.Fill()
		            else
		            endif
                    
		            return -1
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampDistance2Constraint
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
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistance2Constraint/GroupData> groupList = this.groupList

		T item2 = .Item
		  = .
		  = .
		  = .
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistance2Constraint/ClampDistance2Data> dataList = this.dataList

		dataList.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistance2Constraint/ClampDistance2RootInfo> rootInfoList = this.rootInfoList

		rootInfoList.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> rootTeamList = this.rootTeamList

		rootTeamList.RemoveChunk()
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistance2Constraint/GroupData> groupList2 = this.groupList

		groupList2.Remove(teamId) //(Int32 index)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampDistance2Constraint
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
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistance2Constraint/GroupData> groupList = this.groupList

		T item2 = .Item
		  = .
		  = .
		  = .
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistance2Constraint/GroupData> groupList2 = this.groupList

		groupList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampDistance2Constraint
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
		      = local7.
		      = runCount.

		    MagicaCloth.PhysicsManagerTeamData team = .Team
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		    Unity.Collections.NativeArray`1<T> nativeArray0 = teamDataList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = particle.flagList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle2 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Single> frictionList = particle2.frictionList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle3 = .Particle

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> inNextPosList = particle3.InNextPosList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle4 = particle3.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = particle4.posList
		      = runCount.

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.ClampDistance2Constraint/ClampDistance2Job>()
		    this. = constant46
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampDistance2Constraint
	System.Void .ctor()

		base..ctor()
		return


