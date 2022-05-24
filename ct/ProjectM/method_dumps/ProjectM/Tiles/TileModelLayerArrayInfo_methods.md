Type: TileModelLayerArrayInfo


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelLayerArrayInfo
	System.Void InitializeStartIndexes(System.Int32 entityCount)
		this.FloorStart = 
		this.PropStart = 
		this.TerrainStart = entityCount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelLayerArrayInfo
	System.Int32 AddAndReturnIndex(ProjectM.Tiles.TileModelLayerEnum layer)

		if (il2cppMethodInfo != 1)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Int32 propCount = this.PropCount
		System.Int32 local4 = propCount + 1
		this.PropCount = local4
		System.Int32 propStart = this.PropStart
		propStart += propCount
		return propStart
		  = propCount.
		System.Int32 local6 = propCount + 1
		this.FloorCount = local6
		System.Int32 floorStart = this.FloorStart
		floorStart += propCount
		return floorStart
		  = propCount.
		System.Int32 local8 = propCount + 1
		this.TerrainCount = local8
		System.Int32 terrainStart = this.TerrainStart
		terrainStart += propCount
		return terrainStart
		  = propCount.
		System.Int32 local10 = propCount + 1
		this.AbyssCount = local10
		 += propCount
		return constant2



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelLayerArrayInfo
	System.Void SetCount(ProjectM.Tiles.TileModelLayerEnum layer, System.Int32 count)

		if (layer != constant1)

		    if (layer != constant2)

		        if (layer != constant3)

		            if (layer == constant4)
		                this.PropCount = count
		                return
		            endif
                    
		            this.FloorCount = count
		            return
		        endif
                
		        this.TerrainCount = count
		        return
		    endif
            
		    this.AbyssCount = count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelLayerArrayInfo
	System.Void SetStartIndex(ProjectM.Tiles.TileModelLayerEnum layer, System.Int32 startIndex)

		if (layer != constant1)

		    if (layer != constant2)

		        if (layer != constant3)

		            if (layer == constant4)
		                this.PropStart = startIndex
		                return
		            endif
                    
		            this.FloorStart = startIndex
		            return
		        endif
                
		        this.TerrainStart = startIndex
		        return
		    endif
            
		    this.AbyssStart = startIndex
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelLayerArrayInfo
	System.Void GetLayerStartAndCount(ProjectM.Tiles.TileModelLayerEnum layer, System.Int32& start, System.Int32& count)
		 += 1

		if ( != 1)
		    ulong local4 = 0
		    start.m_value = local4
		    count.m_value = local4
		    return
		endif
        
		System.Int32 propStart = this.PropStart
		start.m_value = propStart
		System.Int32 propCount = this.PropCount
		count.m_value = propCount
		return
		System.Int32 floorStart = this.FloorStart
		start.m_value = floorStart
		System.Int32 floorCount = this.FloorCount
		count.m_value = floorCount
		return
		System.Int32 terrainStart = this.TerrainStart
		start.m_value = terrainStart
		System.Int32 terrainCount = this.TerrainCount
		count.m_value = terrainCount
		return
		start.m_value = constant2
		System.Int32 abyssCount = this.AbyssCount
		count.m_value = abyssCount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelLayerArrayInfo
	System.String ToString()
		System.Int32 abyssCount = this.AbyssCount

		System.String string = System.String.Format()

		System.String string2 = System.String.Concat("", string) //(String str0, String str1)
		System.Int32 terrainStart = this.TerrainStart
		System.Int32 terrainCount = this.TerrainCount

		System.String string3 = System.String.Format("Terrain Start: {0} Count: {1} 
        ", string2, string2) //(String format, Object arg0, Object arg1)

		System.String string4 = System.String.Concat(string2, string3) //(String str0, String str1)
		System.Int32 floorStart = this.FloorStart
		System.Int32 floorCount = this.FloorCount

		System.String string5 = System.String.Format("Floor Start: {0} Count: {1} 
        ", string4, string4) //(String format, Object arg0, Object arg1)

		System.String string6 = System.String.Concat(string4, string5) //(String str0, String str1)
		System.Int32 propStart = this.PropStart
		System.Int32 propCount = this.PropCount

		System.String string7 = System.String.Format("Prop Start: {0} Count: {1}", string6, string6) //(String format, Object arg0, Object arg1)

		System.String string8 = System.String.Concat(string6, string7) //(String str0, String str1)
		return string8


