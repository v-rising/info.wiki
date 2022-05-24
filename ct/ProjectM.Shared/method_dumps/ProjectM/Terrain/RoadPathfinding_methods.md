Type: RoadPathfinding


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.RoadPathfinding
	static ProjectM.Terrain.RoadPathfinding/SolverResult TryFindPath(ProjectM.Terrain.WorldRoadGraph& worldRoadGraph, ProjectM.Terrain.BusStopId from, ProjectM.Terrain.BusStopId to, Unity.Collections.NativeArray`1<ProjectM.Terrain.RoadTypePathfindingWeightsElement> roadTypePreferrence, Unity.Collections.NativeList`1<Unity.Mathematics.float3> resultPath)

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetValue()

		    if (boolean2 != False)

		        ProjectM.Terrain.RoadPathfinding/SolverResult solverResult = ProjectM.Terrain.RoadPathfinding.TryFindPath()
		    else

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		    else

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		    endif
            

		    System.String string = System.String.Format("WorldPathfinding.TryFindPath - Could not find 'FromBusStop' that was expected in {0},{1}.", local14, local16) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		return 3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.RoadPathfinding
	static ProjectM.Terrain.RoadPathfinding/SolverResult TryFindPath(ProjectM.Terrain.WorldRoadGraph& worldRoadGraph, System.Int32 fromNodeIndex, System.Int32 toNodeIndex, Unity.Collections.NativeArray`1<ProjectM.Terrain.RoadTypePathfindingWeightsElement> roadTypeWeights, Unity.Collections.NativeList`1<Unity.Mathematics.float3> resultPath)
		ulong local5 = 0
		ulong local6 = 0

		ProjectM.Terrain.WorldRoadGraphBlob value = .Value

		if (fromNodeIndex < )

		    ProjectM.Terrain.WorldRoadGraphBlob value2 = .Value

		    if (toNodeIndex < )

		        if ( == 2)

		            ProjectM.Terrain.WorldRoadGraphBlob value3 = .Value

		            ProjectM.Terrain.WorldRoadGraphBlob/Node item = value3.Item
		            toNodeIndex = fromNodeIndex

		            ProjectM.Terrain.WorldRoadGraphBlob/Node item2 = value3.Item
		              = item.
		              = item2.
		            ulong local13 = 0
		            ulong local14 = 0

		            ..ctor(toNodeIndex, local13, local14) //(Int32 nodeIndex, Single h, Single g)
		            toNodeIndex = fromNodeIndex

		            ..ctor(toNodeIndex, 1000000, 1000000) //(Int32 nodeIndex, Single h, Single g)

		            ..ctor()

		            ..ctor()

		            ..ctor()

		            System.Single f = .F

		            .Push()

		            System.Int32 length = .Length

		            if (length > 0)

		                while (local6 < 0x2710)

		                    System.Int32 length2 = .Length
		                    local5 -= length2
		                    local6 += 1

		                    ProjectM.Terrain.RoadPathfinding/Node node = .Pop()

		                    if ( == local5)
                                goto INSN_182BDF3ED
                            endif

		                    System.Boolean boolean = local5.Add()

		                    ProjectM.Terrain.WorldRoadGraphBlob value4 = .Value

		                    ProjectM.Terrain.WorldRoadGraphBlob/Node item3 = value4.Item

		                    if ( > local6)

		                        ProjectM.Terrain.WorldRoadGraphBlob/Neighbour item4 = .Item

		                        ProjectM.Terrain.RoadPathfinding.Visit()
		                        local6 += 1
		                    endif
                            

		                    System.Int32 length3 = value4.Length
		                endwhile
                        
		                goto INSN_182BDF51A
                        

		                INSN_182BDF3ED:

		                System.Boolean isEmpty = value4.IsEmpty

		                if (isEmpty != False)
                            goto INSN_182BDF49E
                        endif

		                ProjectM.Terrain.WorldRoadGraphBlob/Node item5 = local6.Item

		                item3.Add()

		                System.Boolean boolean2 = item3.ContainsKey(local6) //(TKey key)

		                if (boolean2 == False)
                            goto INSN_182BDF49E
                        endif

		                ProjectM.Terrain.RoadPathfinding/NodeData item6 = item3.Item
		                System.Int32 local36 = item6.PreviousNodeIndex

		                ProjectM.Terrain.WorldRoadGraphBlob/Node item7 = local6.Item

		                item3.Add()
		                System.Int32 local38 = item6.PreviousNodeIndex

		                System.Boolean boolean3 = item3.ContainsKey(local38) //(TKey key)

		                if (boolean3 != False)
                            goto INSN_182BDF450
                        endif

		                INSN_182BDF49E:
		                ulong local40 = 0
		                return local40

		                System.String string = System.String.Format("MinHeap in Pathfinding ran out of capacity. Reached {0} open nodes. Increase capacity?", local40) //(String format, Object arg0)

		                UnityEngine.Debug.LogWarning(string) //(Object message)
		            endif
                    

		            System.Int32 length4 = .Length
		            System.Boolean local45 = length4 > 0
		            System.Boolean local46 = local45 + 1
		        endif
                
		    else
		    endif
            

		    System.String string2 = System.String.Format("WorldPathfinding.TryFindPath - Could not find 'ToNodeIndex' {0} in world path graph.", value2) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.RoadPathfinding
	static System.Single CalculateHeuristic(Unity.Mathematics.float3 start, Unity.Mathematics.float3 end)
		System.Single single = start.z
		System.Single single2 = end.z
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.RoadPathfinding
	static System.Single EuclidianH(Unity.Mathematics.float3 start, Unity.Mathematics.float3 end)
		System.Single single = start.z
		System.Single single2 = end.z
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.RoadPathfinding
	static System.Void Visit(ProjectM.Terrain.WorldRoadGraphBlob/Neighbour next, ProjectM.NativeMinHeap`1<ProjectM.Terrain.RoadPathfinding/Node>& open, Unity.Collections.NativeHashMap`2<System.Int32,ProjectM.Terrain.RoadPathfinding/NodeData> openData, Unity.Collections.NativeHashSet`1<System.Int32> closed, ProjectM.Terrain.RoadPathfinding/Node current, ProjectM.Terrain.RoadPathfinding/Node end, ProjectM.Terrain.RoadPathfinding/SolveJobData& jobData)

		if (constant7 != 0xFFFFFFFFFFFFFFFF)

		    System.Boolean boolean = closed.Contains()

		    if (boolean == False)
		          = closed.

		        if (boolean != False)

		            System.Boolean boolean2 = openData.TryGetValue()

		            if (boolean2 == False)
		            else
		            endif
                    
		              = openData.

		            if ( <= constant12)
                        goto INSN_182BDF853
                    endif

		            openData.set_Item()
		              = closed.
		            ulong local12 = 0

		            System.Single f = .F

		            open.Push(local12, f) //(T value, Single weight)

		            INSN_182BDF853:
		        endif
                
		        return


