Type: CastleFloor


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloor
	Unity.Entities.Entity GetNeighbourFloor(ProjectM.CastleBuilding.CardinalDirection direction)

		if (direction != 0)

		    if (direction != 0)

		        if (direction != 0)

		            if (direction != 1)
		                ulong local2 = 0

		                [instruction error - managed method being called is null]
		                return 
		            endif
                    
		            Unity.Entities.Entity neighbourFloorWest = this.NeighbourFloorWest
		            return neighbourFloorWest
		        endif
                
		        Unity.Entities.Entity neighbourFloorSouth = this.NeighbourFloorSouth
		        return neighbourFloorSouth
		    endif
            
		    Unity.Entities.Entity neighbourFloorEast = this.NeighbourFloorEast
		    return neighbourFloorEast
		endif
        
		Unity.Entities.Entity neighbourFloorNorth = this.NeighbourFloorNorth
		return neighbourFloorNorth



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloor
	Unity.Entities.Entity GetWall(ProjectM.CastleBuilding.CardinalDirection direction)

		if (direction != 0)

		    if (direction != 0)

		        if (direction != 0)

		            if (direction != 1)
		                ulong local2 = 0

		                [instruction error - managed method being called is null]
		                return 
		            endif
                    
		            Unity.Entities.Entity wallWest = this.WallWest
		            return wallWest
		        endif
                
		        Unity.Entities.Entity wallSouth = this.WallSouth
		        return wallSouth
		    endif
            
		    Unity.Entities.Entity wallEast = this.WallEast
		    return wallEast
		endif
        
		Unity.Entities.Entity wallNorth = this.WallNorth
		return wallNorth



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloor
	System.Void SetNeighbourFloor(Unity.Entities.Entity tileModel, ProjectM.CastleBuilding.CardinalDirection direction)

		if (direction != 0)

		    if (direction != 0)

		        if (direction != 0)

		            if (direction == 1)
		                this.NeighbourFloorWest = tileModel
		                return
		            endif
                    
		            this.NeighbourFloorSouth = tileModel
		            return
		        endif
                
		        this.NeighbourFloorEast = tileModel
		        return
		    endif
            
		    this.NeighbourFloorNorth = tileModel
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloor
	System.Void SetWall(Unity.Entities.Entity tileModel, ProjectM.CastleBuilding.CardinalDirection direction)

		if (direction != 0)

		    if (direction != 0)

		        if (direction != 0)

		            if (direction == 1)
		                this.WallWest = tileModel
		                return
		            endif
                    
		            this.WallSouth = tileModel
		            return
		        endif
                
		        this.WallEast = tileModel
		        return
		    endif
            
		    this.WallNorth = tileModel
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloor
	System.Void ClearFloors()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0
		this.NeighbourFloorNorth = 

		[instruction error - managed method being called is null]
		ulong local3 = 0
		this.NeighbourFloorEast = 

		[instruction error - managed method being called is null]
		ulong local4 = 0
		this.NeighbourFloorSouth = 

		[instruction error - managed method being called is null]
		this.NeighbourFloorWest = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloor
	System.Void ClearWalls()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0
		this.WallNorth = 

		[instruction error - managed method being called is null]
		ulong local3 = 0
		this.WallEast = 

		[instruction error - managed method being called is null]
		ulong local4 = 0
		this.WallSouth = 

		[instruction error - managed method being called is null]
		this.WallWest = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloor
	System.String ToString()
		ProjectM.Roofs.RoofCategoryType roofType = this.RoofType

		System.String string = System.String.Format()
		System.Object[] local5 = new System.Object[4]
		Unity.Entities.Entity neighbourFloorNorth = this.NeighbourFloorNorth

		if (local5 != 0)

		    if (local5 == 0)
                goto INSN_180FBE522
            endif
		endif
        
		local5[0] = local5
		Unity.Entities.Entity neighbourFloorEast = this.NeighbourFloorEast

		if (neighbourFloorEast == 0)
            goto INSN_180FBE2AD
        endif

		if (neighbourFloorEast == 0)
            goto INSN_180FBE542
        endif

		INSN_180FBE2AD:
		local5[1] = neighbourFloorEast
		Unity.Entities.Entity neighbourFloorSouth = this.NeighbourFloorSouth

		if (neighbourFloorSouth == 0)
            goto INSN_180FBE300
        endif

		if (neighbourFloorSouth == 0)
            goto INSN_180FBE562
        endif

		INSN_180FBE300:
		local5[2] = neighbourFloorSouth
		Unity.Entities.Entity neighbourFloorWest = this.NeighbourFloorWest

		if (neighbourFloorWest == 0)
            goto INSN_180FBE353
        endif

		if (neighbourFloorWest == 0)
            goto INSN_180FBE582
        endif

		INSN_180FBE353:
		local5[3] = neighbourFloorWest

		System.String string2 = System.String.Format("NeighbourFloorNorth: {0}, NeighbourFloorEast: {1}, NeighbourFloorSouth: {2}, NeighbourFloorWest: {3},
        ", local5) //(String format, Object[] args)
		System.Object[] local12 = new System.Object[4]
		Unity.Entities.Entity wallNorth = this.WallNorth

		if (local12 == 0)
            goto INSN_180FBE3D8
        endif

		if (local12 == 0)
            goto INSN_180FBE5A2
        endif

		INSN_180FBE3D8:
		local12[0] = local12
		Unity.Entities.Entity wallEast = this.WallEast

		if (wallEast == 0)
            goto INSN_180FBE42B
        endif

		if (wallEast == 0)
            goto INSN_180FBE5C2
        endif

		INSN_180FBE42B:
		local12[1] = wallEast
		Unity.Entities.Entity wallSouth = this.WallSouth

		if (wallSouth == 0)
            goto INSN_180FBE47E
        endif

		if (wallSouth == 0)
            goto INSN_180FBE5E2
        endif

		INSN_180FBE47E:
		local12[2] = wallSouth
		Unity.Entities.Entity wallWest = this.WallWest

		if (wallWest == 0)
            goto INSN_180FBE4D1
        endif

		if (wallWest == 0)
            goto INSN_180FBE602
        endif

		INSN_180FBE4D1:
		local12[3] = wallWest

		System.String string3 = System.String.Format("WallNorth: {0}, WallEast: {1}, WallSouth: {2}, WallWest: {3}", local12) //(String format, Object[] args)

		System.String string4 = System.String.Concat(string, string2, string3) //(String str0, String str1, String str2)
		return string4
		throw new System.NullReferenceException()

		INSN_180FBE522:

		INSN_180FBE542:

		INSN_180FBE562:

		INSN_180FBE582:

		INSN_180FBE5A2:

		INSN_180FBE5C2:

		INSN_180FBE5E2:

		INSN_180FBE602:


