Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: Network.Systems.TeleportIncorrectPositionSystem/Network.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation)
		ulong local3 = 0
		  = translation.

		if ("Player: {0}:{1} ({2} ({3})) got outside of map. Teleporting to the closest start waypoint." <= 0x7F800000)

		    if (local8 == 0)

		        if (local5 <= 0x7F800000)
		              = translation.

		            if (local5 == 0x7F800000)
		            else
		                ulong local9 = 0
		            endif
                    

		            if (local5 != 0x7F800000)
                        goto INSN_181D0BC4D
                    endif

		            INSN_181D0BC4D:
		            ulong local10 = 0

		            if (local5 != 0x7F800000)
                        goto INSN_181D0BC60
                    endif

		            INSN_181D0BC60:
		            ulong local11 = 0

		            if (local11 != 0)
                        goto INSN_181D0BCA5
                    endif

		            if (local10 != 0)
                        goto INSN_181D0BCA5
                    endif

		            if (local9 != 0)
                        goto INSN_181D0BCA5
                    endif
		              = translation.

		            if (local3 == 0)
                        goto INSN_181D0C031
                    endif
		        endif
                

		        System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.ControlledBy>()

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.User>()
		        System.Object[] local14 = new System.Object[4]

		        if (local14 == 0)
                    goto INSN_181D0BD2C
                endif

		        if (local14 == 0)
                    goto INSN_181D0C05F
                endif

		        INSN_181D0BD2C:
		        local14[0] = local14

		        if (entity == 0)
                    goto INSN_181D0BD81
                endif

		        if (entity == 0)
                    goto INSN_181D0C07F
                endif

		        INSN_181D0BD81:
		        local14[1] = entity

		        if (entity == 0)
                    goto INSN_181D0BDED
                endif

		        if (entity == 0)
                    goto INSN_181D0C09F
                endif

		        INSN_181D0BDED:
		        local14[2] = entity

		        if (entity == 0)
                    goto INSN_181D0BE3E
                endif

		        if (entity == 0)
                    goto INSN_181D0C0BF
                endif

		        INSN_181D0BE3E:
		        local14[3] = entity

		        System.String string = System.String.Format("Player: {0}:{1} ({2} ({3})) got outside of map. Teleporting to the closest start waypoint.", local14) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)
		          = translation.
		          = .
		          = translation.
		          = .

		        if (local5 > local5)
                    goto INSN_181D0BFB0
                endif
		          = .

		        INSN_181D0BFB0:
		          = .

		        this.SetComponentData<Unity.Transforms.Translation>()

		        this.SetComponentData<ProjectM.LastTranslation>()

		        INSN_181D0C031:
		        return
		        throw new System.IndexOutOfRangeException()

		        INSN_181D0C05F:

		        INSN_181D0C07F:

		        INSN_181D0C09F:

		        INSN_181D0C0BF:



	Generated Pseudocode:

	Declaring Type: Network.Systems.TeleportIncorrectPositionSystem/Network.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(Network.Systems.TeleportIncorrectPositionSystem/<>c__DisplayClass2_0& displayClass)
		this.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: Network.Systems.TeleportIncorrectPositionSystem/Network.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(Network.Systems.TeleportIncorrectPositionSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: Network.Systems.TeleportIncorrectPositionSystem/Network.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		Network.Systems.TeleportIncorrectPositionSystem/Network.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: Network.Systems.TeleportIncorrectPositionSystem/Network.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, Network.Systems.TeleportIncorrectPositionSystem/Network.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Network.Systems.TeleportIncorrectPositionSystem/Network.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(Network.Systems.TeleportIncorrectPositionSystem componentSystem, Network.Systems.TeleportIncorrectPositionSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TeleportIncorrectPositionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: Network.Systems.TeleportIncorrectPositionSystem/Network.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		Network.Systems.TeleportIncorrectPositionSystem/Network.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/Network.Systems.RunWithoutJobSystem_000001F5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: Network.Systems.TeleportIncorrectPositionSystem/Network.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		Network.Systems.TeleportIncorrectPositionSystem/Network.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<Network.Systems.TeleportIncorrectPositionSystem/Network.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<Network.Systems.TeleportIncorrectPositionSystem/Network.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


