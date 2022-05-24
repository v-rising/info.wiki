Type: CastleWall


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleWall
	Unity.Entities.Entity GetFloor(ProjectM.CastleBuilding.CardinalDirection direction)

		if (direction != 0)

		    if (direction != 0)

		        if (direction != 0)

		            if (direction != 1)
		                ulong local2 = 0

		                [instruction error - managed method being called is null]
		                return 
		            endif
                    
		            Unity.Entities.Entity floorWest = this.FloorWest
		            return floorWest
		        endif
                
		        Unity.Entities.Entity floorSouth = this.FloorSouth
		        return floorSouth
		    endif
            
		    Unity.Entities.Entity floorEast = this.FloorEast
		    return floorEast
		endif
        
		return constant3



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleWall
	System.Void SetFloor(Unity.Entities.Entity tileModel, ProjectM.CastleBuilding.CardinalDirection direction)

		if (direction != 0)

		    if (direction != 0)

		        if (direction != 0)

		            if (direction == 1)
		                this.FloorWest = tileModel
		                return
		            endif
                    
		            this.FloorSouth = tileModel
		            return
		        endif
                
		        this.FloorEast = tileModel
		        return
		    endif
            
		    this.FloorNorth = tileModel
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleWall
	System.Void ClearFloors()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0
		this.FloorNorth = 

		[instruction error - managed method being called is null]
		ulong local3 = 0
		this.FloorEast = 

		[instruction error - managed method being called is null]
		ulong local4 = 0
		this.FloorSouth = 

		[instruction error - managed method being called is null]
		this.FloorWest = 
		return


