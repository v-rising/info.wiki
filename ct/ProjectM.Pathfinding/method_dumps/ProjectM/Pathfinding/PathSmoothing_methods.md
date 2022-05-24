Type: PathSmoothing


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathSmoothing
	static System.Void Smooth(Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer> pathBuffer, ProjectM.Pathfinding.PathfindingTerrain& pathfindingTerrain, Unity.Mathematics.float2 pos)
		ulong local3 = 0

		System.Int32 length = pathBuffer.Length

		if (length > 2)

		    ProjectM.Pathfinding.PathBuffer item = pathBuffer.Item
		    System.Int32 2 = 2

		    ProjectM.Pathfinding.PathBuffer item2 = pathBuffer.Item

		    System.Boolean boolean = ProjectM.Pathfinding.PathSmoothing.LineOfSight()

		    if (boolean == False)
		        local3 += 1
		    else
		        System.Int32 1 = 1

		        pathBuffer.RemoveAt(1) //(Int32 index)
		    endif
            

		    System.Int32 length2 = pathBuffer.Length
		    System.Int32 2 = 2
		endif
        

		System.Int32 length3 = pathBuffer.Length

		if (length3 <= 1)
            goto INSN_1852CD991
        endif

		System.Int32 length4 = pathBuffer.Length

		ProjectM.Pathfinding.PathBuffer item3 = pathBuffer.Item

		System.Boolean boolean2 = ProjectM.Pathfinding.PathSmoothing.LineOfSight()

		if (boolean2 == False)
            goto INSN_1852CD991
        endif

		System.Int32 length5 = pathBuffer.Length
		System.Int32 local16 = length5 - 1

		pathBuffer.RemoveAt(local16) //(Int32 index)

		INSN_1852CD991:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathSmoothing
	static System.Boolean LineOfSight(Unity.Mathematics.float2 start, Unity.Mathematics.float2 end, ProjectM.Pathfinding.PathfindingTerrain& pathfindingTerrain)
		ulong local3 = 0
		Unity.Mathematics.int2 startSegment = pathfindingTerrain.StartSegment
		Unity.Mathematics.int2 segmentCount = pathfindingTerrain.SegmentCount
		ulong local6 = 0
		System.UInt64 local8 = local7 * 
		System.Single local9 = end.x
		local9 += local9
		System.UInt64 local11 = (System.UInt64) local3 / 40
		local9 -= startSegment
		local11 += local11
		local9 -= startSegment
		System.Single local12 = local9 * segmentCount
		local12 += local9
		Unity.Collections.NativeArray`1<System.Boolean> filledSegments = pathfindingTerrain.FilledSegments

		if (constant3 == local3)

		    pathfindingTerrain.FillSegment()
		endif
        
		 -= local12
		System.Int64 local17 = 0x3200
		local3 -= local12
		System.Int32 local18 = local3 * segmentCount

		..ctor(1, local17, local17) //(Single cellSize, Int32 gridSizeX, Int32 gridSizeY)

		.InitializeTraversal()

		Unity.Mathematics.int2 xY = .XY
		//Looks like there should be an integer division here but the divisor couldn't be resolved.
		local23 += local23
		Unity.Mathematics.int2 startSegment2 = pathfindingTerrain.StartSegment
		System.UInt64 local26 = (System.UInt64) xY / 40
		local23 -= startSegment2
		local26 += local26
		local23 -= startSegment2
		local23 += local23

		if (constant11 != local3)
            goto INSN_1852CD27C
        endif

		pathfindingTerrain.FillSegment()

		INSN_1852CD27C:
		ulong local29 = 0

		Unity.Mathematics.int2 xY2 = .XY
		Unity.Mathematics.int2 startSegment3 = pathfindingTerrain.StartSegment
		System.Int32 local32 = xY2.x
		local32 -= local29
		xY2 -= local29
		Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData> terrain = pathfindingTerrain.Terrain

		System.Boolean boolean = terrain.Equals(local3) //(TerrainData other)

		if (boolean == False)
            goto INSN_1852CD7A2
        endif

		System.Boolean boolean2 = .UpdateTraversal()

		if (boolean2 != False)
            goto INSN_1852CD1E1
        endif

		.InitializeTraversal()

		Unity.Mathematics.int2 xY3 = .XY
		//Looks like there should be an integer division here but the divisor couldn't be resolved.
		local41 += local41
		Unity.Mathematics.int2 startSegment4 = pathfindingTerrain.StartSegment
		System.UInt64 local44 = (System.UInt64) xY3 / 40
		local41 -= startSegment4
		local44 += local44
		local41 -= startSegment4
		local41 += local41

		if (constant22 != local3)
            goto INSN_1852CD40B
        endif

		pathfindingTerrain.FillSegment()

		INSN_1852CD40B:
		ulong local47 = 0

		Unity.Mathematics.int2 xY4 = .XY
		Unity.Mathematics.int2 startSegment5 = pathfindingTerrain.StartSegment
		System.Int32 local50 = xY4.x
		local50 -= local47
		xY4 -= local47

		System.Boolean boolean3 = .Equals(local3) //(TerrainData other)

		if (boolean3 == False)
            goto INSN_1852CD7A2
        endif

		System.Boolean boolean4 = .UpdateTraversal()

		if (boolean4 != False)
            goto INSN_1852CD370
        endif

		.InitializeTraversal()

		Unity.Mathematics.int2 xY5 = .XY
		//Looks like there should be an integer division here but the divisor couldn't be resolved.
		local59 += local59
		Unity.Mathematics.int2 startSegment6 = pathfindingTerrain.StartSegment
		System.UInt64 local62 = (System.UInt64) xY5 / 40
		local59 -= startSegment6
		local62 += local62
		local59 -= startSegment6
		local59 += local59

		if (constant33 != local3)
            goto INSN_1852CD57B
        endif

		pathfindingTerrain.FillSegment()

		INSN_1852CD57B:
		ulong local65 = 0

		Unity.Mathematics.int2 xY6 = .XY
		Unity.Mathematics.int2 startSegment7 = pathfindingTerrain.StartSegment
		System.Int32 local68 = xY6.x
		local68 -= local65
		xY6 -= local65

		System.Boolean boolean5 = .Equals(local3) //(TerrainData other)

		if (boolean5 == False)
            goto INSN_1852CD7A2
        endif

		System.Boolean boolean6 = .UpdateTraversal()

		if (boolean6 != False)
            goto INSN_1852CD4E0
        endif

		.InitializeTraversal()

		Unity.Mathematics.int2 xY7 = .XY
		//Looks like there should be an integer division here but the divisor couldn't be resolved.
		local77 += local77
		Unity.Mathematics.int2 startSegment8 = pathfindingTerrain.StartSegment
		System.UInt64 local80 = (System.UInt64) xY7 / 40
		local77 -= startSegment8
		local80 += local80
		local77 -= startSegment8
		local77 += local77

		if (constant44 != local3)
            goto INSN_1852CD6ED
        endif

		pathfindingTerrain.FillSegment()

		INSN_1852CD6ED:
		ulong local83 = 0

		Unity.Mathematics.int2 xY8 = .XY
		Unity.Mathematics.int2 startSegment9 = pathfindingTerrain.StartSegment
		System.Int32 local86 = xY8.x
		local86 -= local83
		xY8 -= local83

		System.Boolean boolean7 = .Equals(local3) //(TerrainData other)

		if (boolean7 == False)
            goto INSN_1852CD7A2
        endif

		System.Boolean boolean8 = .UpdateTraversal()

		if (boolean8 != False)
            goto INSN_1852CD652
        endif

		INSN_1852CD7A2:
		ulong local93 = 0
		return local93


