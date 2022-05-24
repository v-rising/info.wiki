Type: AStar


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.AStar
	static System.Single Visit(Unity.Mathematics.int2 position, ProjectM.NativeMinHeap`1<ProjectM.Pathfinding.AStar/Node>& open, Unity.Collections.NativeHashMap`2<Unity.Mathematics.int2,ProjectM.Pathfinding.AStar/NodeData> openData, Unity.Collections.NativeHashSet`1<Unity.Mathematics.int2> closed, ProjectM.Pathfinding.AStar/Node current, ProjectM.Pathfinding.AStar/Node end, ProjectM.Pathfinding.AStar/VisitConstants`1<T>& data, System.Single requirement)
		ulong local8 = 0
		ulong local10 = 0

		System.Boolean boolean = closed.Contains(position) //(T item)

		if (boolean == False)

		    System.Int32 int32 = closed.TerrainIndexForWorldTile(position) //(int2 worldTile)

		    if (int32 < closed)

		        Unity.Mathematics.int2 int2 = closed.LocalSegmentFromWorldTile(position) //(int2 worldTile)

		        System.Boolean boolean2 = closed.SegmentOutOfBounds(int2) //(int2 localSegment)

		        if (boolean2 == False)

		            System.Boolean boolean3 = closed.SegmentExists(int2) //(int2 localSegment)

		            if (boolean3 == False)
		                closed.m_Data = 
		                closed. = 
		                closed. = 
		                closed. = 
		                closed. = 
		                closed. = 
		                closed. = 
		                closed. = 
		                closed. = 
		                closed. = 
		                closed. = boolean3

		                closed.FillSegment(int2) //(int2 localSegment)
		            endif
                    

		            System.Byte byte = closed.Get(3) //(TerrainType terrainType)

		            if (byte != constant16)
                        goto INSN_184A99487
                    endif

		            System.Single single = ProjectM.Pathfinding.TerrainData.Reduce()

		            System.Boolean isPositiveInfinity = System.Single.IsPositiveInfinity(single) //(Single f)

		            if (isPositiveInfinity != False)
                        goto INSN_184A99487
                    endif

		            if (isPositiveInfinity == False)
                        goto INSN_184A99353
                    endif

		            if (isPositiveInfinity != False)
                        goto INSN_184A99487
                    endif

		            INSN_184A99353:

		            System.Boolean boolean4 = openData.TryGetValue(position, local8) //(TKey key, TValue& item)

		            if (boolean4 != False)
                        goto INSN_184A99378
                    endif

		            INSN_184A99378:

		            if (boolean4 != False)
                        goto INSN_184A9938F
                    endif

		            INSN_184A9938F:

		            openData.set_Item()

		            System.Single single2 = .CalculateHeuristic(position, position) //(int2 start, int2 end)
		            ulong local34 = 0

		            System.Single f = .F

		            open.Push(local34, f) //(T value, Single weight)
		            f = single
		        else
		        endif
                
		        return constant10



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.AStar
	static System.Void ReconstructPath(Unity.Collections.NativeHashMap`2<Unity.Mathematics.int2,ProjectM.Pathfinding.AStar/NodeData> nodeData, Unity.Mathematics.int2 current, Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer> pathBuffer)

		System.Int32 int32 = pathBuffer.Add()

		System.Boolean boolean = nodeData.ContainsKey(current) //(TKey key)

		if (boolean != False)

		    TValue item = .Item

		    System.Int32 int322 = pathBuffer.Add()

		    System.Boolean boolean2 = nodeData.ContainsKey()

		    if (boolean2 == False)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.AStar
	static System.Single EuclidianH(Unity.Mathematics.int2 start, Unity.Mathematics.int2 end)

		System.Single single = Unity.Mathematics.math.distance()
		return single



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.AStar
	static System.Single DiagonalH(Unity.Mathematics.int2 start, Unity.Mathematics.int2 end)
		System.Int32 local2 = start.x
		local2 -= end
		start -= end
		System.Int32 local3 = start.x
		if (local3 <= start) System.Int32 local4 = start.x
		if (local2 >= local4) local2 = local4
		System.Single local5 =  * -0.58599997
		System.Single local6 = local5 * 1.05
		return local6


