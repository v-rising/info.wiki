Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.CastleBuilding.CastleRoomEvent& castleRoomEvent)
		System.Object[] local2 = new System.Object[4]

		if (local2 != 0)

		    if (local2 == 0)
                goto INSN_184969881
            endif
		endif
        
		local2[0] = local2
		ProjectM.CastleBuilding.CastleRoomEventType eventType = castleRoomEvent.EventType

		if (eventType == 0)
            goto INSN_184969773
        endif

		if (eventType == 0)
            goto INSN_1849698A1
        endif

		INSN_184969773:
		local2[1] = eventType

		if (constant27 == 0)
            goto INSN_1849697C3
        endif

		if (constant27 == 0)
            goto INSN_1849698C1
        endif

		INSN_1849697C3:
		local2[2] = constant27
		System.Boolean merged = castleRoomEvent.Merged

		if (merged == False)
            goto INSN_184969815
        endif

		if (merged == False)
            goto INSN_1849698E1
        endif

		INSN_184969815:
		local2[3] = merged

		System.String string = System.String.Format("RoomSearch - IsServer:{0} - CastleRoomEvent: {1}, {2}, merged={3}", local2) //(String format, Object[] args)

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_184969881:

		INSN_1849698A1:

		INSN_1849698C1:

		INSN_1849698E1:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/<>c__DisplayClass11_0& displayClass)
		this.isServer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/<>c__DisplayClass11_0& displayClass)
		displayClass.isServer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.CastleBuilding.CastleRoomEvent castleRoomEvent = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(castleRoomEvent) //(CastleRoomEvent& castleRoomEvent)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem componentSystem, ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CastleBuildingSearchRoomSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


