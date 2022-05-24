Type: <>c__DisplayClass_ShowTileCollisionHistory


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionHistorySystem/ProjectM.<>c__DisplayClass_ShowTileCollisionHistory
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.Network.TileCollisionHistoryElement> tileCollisionHistoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.TileCollisionHistoryMetadataElement> tileCollisionHistoryMetadataBuffer, ProjectM.DrawGrid& showGrid)

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		Unity.Collections.NativeArray`1<System.Byte> nativeArray2 = .Reinterpret<System.Byte>()

		Unity.Collections.NativeArray`1<T> nativeArray3 = .AsNativeArray()

		Unity.Collections.NativeArray`1<Unity.Mathematics.int2> nativeArray4 = .Reinterpret<Unity.Mathematics.int2>()

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		Unity.Entities.DynamicBuffer`1<UnityEngine.Color32> dynamicBuffer = .Reinterpret<UnityEngine.Color32>()
		System.Int64 local12 = 0x9C4

		.ResizeUninitialized(local12) //(Int32 length)

		Unity.Collections.NativeArray`1<T> nativeArray5 = .AsNativeArray()
		System.Int32 currentFrame = this.currentFrame
		ulong local15 = 0
		ulong local16 = 0
		 += currentFrame
		System.UInt64 local18 = (System.UInt64) currentFrame / 120
		local18 += local18
		System.Int64 local19 = local18 * 120
		currentFrame -= local19
		System.Int64 local20 = currentFrame * 0x9C4
		System.UInt64 local22 = (System.UInt64) local15 / 50
		local22 += local22
		System.Int64 local23 = local22 * 50
		local15 -= local23
		System.Int32 0 = 0
		ulong local24 = 0

		System.Boolean boolean = ProjectM.Tiles.TileUtility.InsideMap(local15) //(int2 tile)

		if (boolean == False)

		    UnityEngine.Color magenta = UnityEngine.Color.magenta

		    UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit(local15) //(Color c)
		else

		    if (boolean > False)
		    endif
            

		    if (local24 <= 2)
                goto INSN_184731C92
            endif

		    INSN_184731C92:

		    if (local24 != 0)
                goto INSN_184731C9A
            endif

		    INSN_184731C9A:

		    if (local24 <= 4)
                goto INSN_184731CA3
            endif

		    INSN_184731CA3:
		endif
        
		tileCollisionHistoryBuffer.m_Buffer = boolean
		local15 += 1
		local16 += 1
		local24.m_value = entity
		boolean += entity
		local24. = boolean
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionHistorySystem/ProjectM.<>c__DisplayClass_ShowTileCollisionHistory
	System.Void ReadFromDisplayClass(ProjectM.ShowTileCollisionHistorySystem/<>c__DisplayClass6_0& displayClass)
		System.Int32 currentFrame = displayClass.currentFrame
		  = displayClass.
		this.currentFrame = currentFrame
		this.getColoredGridBuffer = constant1
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionHistorySystem/ProjectM.<>c__DisplayClass_ShowTileCollisionHistory
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.ShowTileCollisionHistorySystem/ProjectM.<>c__DisplayClass_ShowTileCollisionHistory/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.Network.TileCollisionHistoryMetadataElement> runtime_tileCollisionHistoryMetadataBuffer = runtimes.runtime_tileCollisionHistoryMetadataBuffer
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionHistorySystem/ProjectM.<>c__DisplayClass_ShowTileCollisionHistory
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ShowTileCollisionHistorySystem/ProjectM.<>c__DisplayClass_ShowTileCollisionHistory/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    ProjectM.DrawGrid drawGrid = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionHistorySystem/ProjectM.<>c__DisplayClass_ShowTileCollisionHistory
	System.Void ScheduleTimeInitialize(ProjectM.ShowTileCollisionHistorySystem componentSystem, ProjectM.ShowTileCollisionHistorySystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ShowTileCollisionHistorySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)
		return


