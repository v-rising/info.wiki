Type: RestoreDistanceConstraint


	Generated Pseudocode:

	Declaring Type: MagicaCloth.RestoreDistanceConstraint
	System.Void Create()
		MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceGroupData> fixedNativeList = new MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceGroupData>()

		fixedNativeList..ctor()
		this.groupList = fixedNativeList
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>[] local2 = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>[3]
		this.dataList = local2
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>[] local3 = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>[3]
		this.refDataList = local3
		ulong local4 = 0
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData> fixedChunkNativeArray = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>()

		fixedChunkNativeArray..ctor()

		if (fixedChunkNativeArray != 0)

		    if (fixedChunkNativeArray == 0)
                goto INSN_183616B87
            endif
		endif
        
		fixedChunkNativeArray. = fixedChunkNativeArray
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> fixedChunkNativeArray2 = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>()

		fixedChunkNativeArray2..ctor()

		if (fixedChunkNativeArray2 == 0)
            goto INSN_183616B45
        endif

		if (fixedChunkNativeArray2 == 0)
            goto INSN_183616B97
        endif

		INSN_183616B45:
		fixedChunkNativeArray2. = fixedChunkNativeArray2
		local4 += 1
		return
		throw new System.NullReferenceException()

		INSN_183616B87:

		INSN_183616B97:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RestoreDistanceConstraint
	System.Void Release()
		MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceGroupData> groupList = this.groupList

		groupList.Dispose()
		ulong local2 = 0
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>[] dataList = this.dataList
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData> fixedChunkNativeArray = dataList[local2]

		fixedChunkNativeArray.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>[] refDataList = this.refDataList
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> fixedChunkNativeArray2 = refDataList[local2]

		fixedChunkNativeArray2.Dispose()
		local2 += 1
		this.dataList = 0
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RestoreDistanceConstraint
	System.Int32 AddGroup(System.Int32 teamId, MagicaCloth.BezierParam mass, System.Single velocityInfluence, MagicaCloth.BezierParam structStiffness, MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[] structDataArray, MagicaCloth.ReferenceDataIndex[] structRefDataArray, System.Boolean useBend, MagicaCloth.BezierParam bendStiffness, MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[] bendDataArray, MagicaCloth.ReferenceDataIndex[] bendRefDataArray, System.Boolean useNear, MagicaCloth.BezierParam nearStiffness, MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[] nearDataArray, MagicaCloth.ReferenceDataIndex[] nearRefDataArray)
		ulong local15 = 0

		if ( != 0)

		    if ( != 0)

		        if ( != 0)

		            if ( != 0)

		                MagicaCloth.MagicaPhysicsManager local16 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		                ulong local17 = 0

		                MagicaCloth.PhysicsManagerTeamData local18 = local16.Team
		                MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> local19 = local18.teamDataList
		                ulong local20 = 0
		                ulong local21 = 0

		                .Setup(mass) //(BezierParam bezier)
		                ulong local22 = 0

		                .Setup(mass) //(BezierParam bezier)
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>[] local23 = this.dataList
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData> local24 = local23[0]

		                MagicaCloth.ChunkData local25 = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>[] local26 = this.refDataList
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> local28 = local26[0]

		                MagicaCloth.ChunkData local29 = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>[] local30 = this.dataList
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData> local32 = local30[0]
		                Unity.Collections.NativeArray`1<T> local33 = local32.nativeArray0

		                MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData, MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>[] local34 = this.refDataList
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> local35 = local34[0]
		                Unity.Collections.NativeArray`1<T> local36 = local35.nativeArray0

		                MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.ReferenceDataIndex, MagicaCloth.ReferenceDataIndex>()

		                if ( != 0)

		                    if ( != 0)
		                        ulong local37 = 0

		                        .Setup()
		                        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>[] local38 = this.dataList
		                        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData> local39 = local38[1]

		                        MagicaCloth.ChunkData local40 = .AddChunk()
		                        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>[] local41 = this.refDataList
		                        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> local42 = local41[1]

		                        MagicaCloth.ChunkData local43 = .AddChunk()
		                        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>[] local44 = this.dataList
		                        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData> local45 = local44[1]
		                        Unity.Collections.NativeArray`1<T> local46 = local45.nativeArray0

		                        MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData, MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>()
		                        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>[] local47 = this.refDataList
		                        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> local48 = local47[1]
		                        Unity.Collections.NativeArray`1<T> local49 = local48.nativeArray0

		                        MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.ReferenceDataIndex, MagicaCloth.ReferenceDataIndex>()
		                    endif
                            

		                    if ( == 0)
                                goto INSN_1836164FF
                            endif

		                    if ( == 0)
                                goto INSN_1836164FF
                            endif
		                    ulong local50 = 0

		                    .Setup()
		                    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>[] local51 = this.dataList
		                    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData> local52 = local51[2]

		                    MagicaCloth.ChunkData local53 = .AddChunk()
		                    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>[] local54 = this.refDataList
		                    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> local55 = local54[2]

		                    MagicaCloth.ChunkData local56 = .AddChunk()
		                    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>[] local57 = this.dataList
		                    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData> local58 = local57[2]
		                    Unity.Collections.NativeArray`1<T> local59 = local58.nativeArray0

		                    MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData, MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>()
		                    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>[] local60 = this.refDataList
		                    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> local61 = local60[2]
		                    Unity.Collections.NativeArray`1<T> local62 = local61.nativeArray0

		                    MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.ReferenceDataIndex, MagicaCloth.ReferenceDataIndex>()

		                    INSN_1836164FF:
		                    MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceGroupData> local63 = this.groupList
		                    local55. = local62
		                    local55.nativeArray0 = 
		                    local55.nativeArray1 = local62
		                    local55.nativeLength = 
		                    local55. = local62



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RestoreDistanceConstraint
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
		MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceGroupData> groupList = this.groupList

		T item2 = .Item
		ulong local11 = 0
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

		MagicaCloth.ChunkData dataChunk = .GetDataChunk()

		MagicaCloth.ChunkData refChunk = .GetRefChunk()

		if (refChunk > 0)
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>[] dataList = this.dataList
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData> fixedChunkNativeArray = dataList[local11]

		    fixedChunkNativeArray.RemoveChunk()
		else
		endif
        

		if (refChunk <= 0)
            goto INSN_183616FE8
        endif
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>[] refDataList = this.refDataList
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> fixedChunkNativeArray2 = refDataList[local11]

		fixedChunkNativeArray2.RemoveChunk()

		INSN_183616FE8:
		local11 += 1
		MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceGroupData> groupList2 = this.groupList

		groupList2.Remove()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RestoreDistanceConstraint
	System.Void ChangeParam(System.Int32 teamId, MagicaCloth.BezierParam mass, System.Single velocityInfluence, MagicaCloth.BezierParam structStiffness, System.Boolean useBend, MagicaCloth.BezierParam bendStiffness, System.Boolean useNear, MagicaCloth.BezierParam nearStiffness)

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
		MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceGroupData> groupList = this.groupList

		T item2 = .Item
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

		.Setup(mass) //(BezierParam bezier)

		.Setup()

		.Setup()

		.Setup()
		MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceGroupData> groupList2 = this.groupList

		groupList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RestoreDistanceConstraint
	System.Int32 GetIterationCount()
		System.Int32 iteration = this.iteration
		return iteration



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RestoreDistanceConstraint
	Unity.Jobs.JobHandle SolverConstraint(System.Int32 runCount, System.Single dtime, System.Single updatePower, System.Int32 iteration, Unity.Jobs.JobHandle jobHandle)
		  = runCount.

		System.Int32 count = .Count

		if (count != 0)
		    System.Int64 local9 = 2
		      = runCount.

		    System.Int32 count2 = .Count

		    if (count2 != 0)
		        ulong local11 = 0
		          = runCount.
		          = runCount.
		          = local11.
		          = runCount.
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
		        MagicaCloth.FixedChunkNativeArray`1<System.Single> frictionList = particle4.frictionList
		        Unity.Collections.NativeArray`1<T> nativeArray05 = frictionList.nativeArray0
		          = runCount.

		        MagicaCloth.PhysicsManagerParticleData particle5 = .Particle
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> basePosList = particle5.basePosList
		        Unity.Collections.NativeArray`1<T> nativeArray06 = basePosList.nativeArray0
		          = runCount.

		        MagicaCloth.PhysicsManagerParticleData particle6 = .Particle

		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> inNextPosList = particle6.InNextPosList
		        Unity.Collections.NativeArray`1<T> nativeArray07 = inNextPosList.nativeArray0
		          = runCount.

		        MagicaCloth.PhysicsManagerParticleData particle7 = particle6.Particle

		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> outNextPosList = particle7.OutNextPosList
		        Unity.Collections.NativeArray`1<T> nativeArray08 = outNextPosList.nativeArray0
		          = runCount.

		        MagicaCloth.PhysicsManagerParticleData particle8 = particle7.Particle
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = particle8.posList
		        Unity.Collections.NativeArray`1<T> nativeArray09 = posList.nativeArray0
		          = runCount.

		        MagicaCloth.PhysicsManagerParticleData particle9 = particle7.Particle

		        System.Int32 length = particle9.Length

		        Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.RestoreDistanceConstraint/DistanceJob>()
		          = runCount.

		        MagicaCloth.PhysicsManagerParticleData particle10 = .Particle

		        particle10.SwitchingNextPosList()
		    endif
            
		    this. = 
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RestoreDistanceConstraint
	System.Void .ctor()

		base..ctor()
		return


