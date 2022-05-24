Type: <>c__DisplayClass_ToggleActiveCritterGroups


	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CritterGroup& critterGroup, Unity.Transforms.LocalToWorld& localToWorld)
		ulong local4 = 0
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 position = .Position
		  = this.
		//UNKNOWN CLASS OFFSET READ HERE
		System.Single single = position.z

		if (localToWorld > 1)
		      = single.

		    if ( > constant5)
		        System.Single local9 = position.x
		    endif
            
		    single += 12

		    if ( == constant5)
		    endif
            

		    .Add()
		    System.Single escapeZoneRadius = critterGroup.EscapeZoneRadius

		    if (escapeZoneRadius >= )
                goto INSN_181B295F0
            endif
		    System.Single activationZoneRadius = critterGroup.ActivationZoneRadius

		    if (activationZoneRadius >= )
                goto INSN_181B295E7
            endif
		    System.Single resetZoneRadius = critterGroup.ResetZoneRadius
		    ulong local13 = 0
		    critterGroup.InnerActiveSphere = local13

		    INSN_181B295E7:
		    critterGroup.InnerActiveSphere = 2

		    INSN_181B295F0:
		    critterGroup.InnerActiveSphere = 3
		    return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups
	System.Void ReadFromDisplayClass(CritterGroupSystem/<>c__DisplayClass7_0& displayClass)
		this.playerPositions = constant1
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Mathematics.float3> closestPlayerPosPerEntity = displayClass.closestPlayerPosPerEntity
		this.closestPlayerPosPerEntity = closestPlayerPosPerEntity
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups
	System.Void WriteToDisplayClass(CritterGroupSystem/<>c__DisplayClass7_0& displayClass)
		displayClass.playerPositions = constant1
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Mathematics.float3> closestPlayerPosPerEntity = this.closestPlayerPosPerEntity
		displayClass.closestPlayerPosPerEntity = closestPlayerPosPerEntity
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CritterGroup critterGroup = .For(local5) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups
	System.Void ScheduleTimeInitialize(CritterGroupSystem componentSystem, CritterGroupSystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CritterGroupSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups/RunWithoutJobSystem_00000053$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups <>c__DisplayClass_ToggleActiveCritterGroups = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<CritterGroupSystem/<>c__DisplayClass_ToggleActiveCritterGroups>()
		return


