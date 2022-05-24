Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.CastleBuilding.CastleRoomEvent& castleRoomEvent)

		this.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.RoomRoofUpdateSystem/<>c__DisplayClass8_0& displayClass)
		this.roomsToProcess = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.CastleBuilding.RoomRoofUpdateSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastleBuilding.RoomRoofUpdateSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.CastleBuilding.CastleRoomEvent castleRoomEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.RoomRoofUpdateSystem componentSystem, ProjectM.CastleBuilding.RoomRoofUpdateSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RoomRoofUpdateSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return


