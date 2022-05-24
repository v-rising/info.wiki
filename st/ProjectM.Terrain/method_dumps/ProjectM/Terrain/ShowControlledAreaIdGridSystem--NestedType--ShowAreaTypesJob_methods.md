Type: ShowAreaTypesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ShowControlledAreaIdGridSystem/ShowAreaTypesJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		System.Int32 local5 = chunk.m_BatchStartEntityIndex

		ProjectM.DrawTileGridJob`1/Chunk<TShowGridComponent> local6 = .GetChunk()
		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> local7 = local6._Translations
		Unity.Collections.NativeArray`1<ProjectM.DrawGrid> local8 = local6._DrawGrids
		Unity.Entities.BufferAccessor`1<ProjectM.DrawGridBuffer> local9 = local6._ColorBuffers
		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.ControlledAreaPaintColorsBuffer> local10 = this.PaintAreaColorsHandle

		System.Boolean local11 = chunk.Has<ProjectM.Terrain.ControlledAreaPaintColorsBuffer>(local10) //(BufferTypeHandle`1 chunkBufferTypeHandle)
		ulong local12 = 0

		if (local11 == False)
		    System.Int32 2 = 2
		    System.Int64 local14 = 1
		    System.Int64 local15 = 256
		    System.Int64 local16 = 0x24AD37F

		    ..ctor()
		    ulong local17 = 0
		    ulong local18 = 0
		    ulong local19 = 0
		    ulong local20 = 0

		    [instruction error - managed method being called is null]
		    ulong local21 = 0

		    System.Int64 local22 = System.Convert.ToInt64(local17) //(UInt32 value)
		    System.Int64 local23 = 184
		    System.Int64 local24 = 133
		    System.Int64 local25 = 55
		    local12.m_value = local22

		    [instruction error - managed method being called is null]
		    ulong local27 = 0

		    UnityEngine.Color local28 = UnityEngine.Color32.op_Implicit(local17) //(Color32 c)
		    ulong local29 = 0

		    ColorHSV local31 = ColorHSV.FromRGB(local17) //(Color color)

		    if ( > local14)
		        ulong local36 = 0
		        ulong local37 = 0

		        UnityEngine.Color local38 = local16.ToRGB()
		        ulong local39 = 0

		        UnityEngine.Color32 local41 = UnityEngine.Color32.op_Implicit()
		        ulong local42 = 0
		        System.Int32 local43 = local41.rgba

		        [instruction error - managed method being called is null]
		        local14 += 1
		        local17.m_value = local41
		        local17 += 4

		        if (local14 < )
		        endif
                
		    endif
            
		endif
        
		ulong local44 = 0
		ulong local45 = 0

		System.Int32 local46 = chunk.Count

		if (local46 <= 0)
            goto INSN_18108BD69
        endif

		while (local11 != False)
		    Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.ControlledAreaPaintColorsBuffer> local47 = this.PaintAreaColorsHandle

		    Unity.Entities.BufferAccessor`1<ProjectM.Terrain.ControlledAreaPaintColorsBuffer> local48 = chunk.GetBufferAccessor<ProjectM.Terrain.ControlledAreaPaintColorsBuffer>()

		    Unity.Entities.DynamicBuffer`1<T> local49 = chunk.Item

		    Unity.Collections.NativeArray`1<T> local50 = chunk.AsNativeArray()

		    ProjectM.DrawTileGridJob`1/Instance<TShowGridComponent> local52 = chunk.GetInstance()
		    ProjectM.Terrain.TerrainChunkLookup local53 = this.TerrainChunks
		    ulong local54 = 0


