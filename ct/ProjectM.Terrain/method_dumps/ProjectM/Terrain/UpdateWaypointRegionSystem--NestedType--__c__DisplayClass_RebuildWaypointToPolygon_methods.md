Type: <>c__DisplayClass_RebuildWaypointToPolygon


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon
	System.Void OriginalLambdaBody()
		ulong local1 = 0
		System.Int32 2 = 2

		Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = .GetKeyValueArrays()
		Unity.Collections.NativeArray`1<TValue> values = keyValueArrays.Values

		.Clear()
		ulong local5 = 0

		System.Int32 length = .Length

		if (length > 0)
		    ulong local7 = 0
		    ulong local8 = 0

		    [instruction error - managed method being called is null]
		    ulong local9 = 0

		    if ( > local9)
		        ulong local10 = 0

		        System.Boolean boolean = local8.Contains()

		        if (boolean != False)

		            Unity.Entities.DynamicBuffer`1<T> item = local8.Item

		            Unity.Entities.DynamicBuffer`1<Unity.Mathematics.float2> dynamicBuffer = local8.Reinterpret<Unity.Mathematics.float2>()

		            Unity.Collections.NativeArray`1<T> nativeArray = local8.AsNativeArray()

		            System.Boolean isInPolygon = ProjectM.Terrain.PolygonUtilities.IsInPolygon()

		            if (isInPolygon != False)
                        goto INSN_1828C9679
                    endif
		        endif
                
		        local9 += 1
		        local10 += 44

		        INSN_1828C9679:
		    endif
            

		    .Add()
		    local5 += 1
		    local7 += 20

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon
	System.Void ReadFromDisplayClass(ProjectM.Terrain.UpdateWaypointRegionSystem/<>c__DisplayClass11_0& displayClass)
		this.chunkWaypoints = constant1
		Unity.Collections.NativeList`1<ProjectM.Terrain.UpdateWaypointRegionSystem/WaypointInPolygonCache> waypointToPolygon = displayClass.waypointToPolygon
		this.waypointToPolygon = waypointToPolygon
		Unity.Collections.NativeArray`1<ProjectM.Terrain.UpdateWaypointRegionSystem/WaypointRegionCache> mapRegions = displayClass.mapRegions
		this.mapRegions = mapRegions
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon
	System.Void WriteToDisplayClass(ProjectM.Terrain.UpdateWaypointRegionSystem/<>c__DisplayClass11_0& displayClass)
		displayClass.chunkWaypoints = constant1
		Unity.Collections.NativeList`1<ProjectM.Terrain.UpdateWaypointRegionSystem/WaypointInPolygonCache> waypointToPolygon = this.waypointToPolygon
		displayClass.waypointToPolygon = waypointToPolygon
		Unity.Collections.NativeArray`1<ProjectM.Terrain.UpdateWaypointRegionSystem/WaypointRegionCache> mapRegions = this.mapRegions
		displayClass.mapRegions = mapRegions
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.UpdateWaypointRegionSystem componentSystem, ProjectM.Terrain.UpdateWaypointRegionSystem/<>c__DisplayClass11_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.WorldRegionPolygonVertex> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.WorldRegionPolygonVertex>()
		  = bufferFromEntity.
		this._BufferFromEntity_WorldRegionPolygonVertex_0 = constant8
		this. = 
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon
	static System.Void RunWithoutJobSystem(System.Void* jobData)
		ulong local1 = 0

		System.Boolean isEnabled = Unity.Burst.BurstCompiler.IsEnabled

		if (isEnabled != False)
		    System.IntPtr deferredCompilation = ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon/ProjectM.Terrain.RunWithoutJobSystem_000001C7$BurstDirectCall.DeferredCompilation

		    System.Void* iLPPMethodFunctionPointer = Unity.Burst.BurstCompiler.GetILPPMethodFunctionPointer(deferredCompilation) //(IntPtr ilppMethod)
		    ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon/ProjectM.Terrain.RunWithoutJobSystem_000001C7$BurstDirectCall.Pointer = iLPPMethodFunctionPointer
		    System.IntPtr pointer = ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon/ProjectM.Terrain.RunWithoutJobSystem_000001C7$BurstDirectCall.Pointer

		    if (pointer != 0)
		    endif
            

		    ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon.RunWithoutJobSystem$BurstManaged(jobData) //(Void* jobData)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


