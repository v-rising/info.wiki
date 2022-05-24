Type: CalculateRelevantAabbs


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileHeightsConversionSystem/CalculateRelevantAabbs
	System.Void Execute(System.Int32 index)
		 += Enqueue

		System.Boolean boolean = this.Contains()

		if (boolean != False)

		    System.Boolean isCreated = .IsCreated

		    if (isCreated != False)

		        Unity.Physics.Collider value = .Value

		        [instruction error - managed method being called is null]
		          = value.
		        ProjectM.Physics.CollisionFilterFlags validFilterFlags = this.ValidFilterFlags

		        if ( != validFilterFlags)

		            Unity.Physics.Aabb aabb = .CalculateAabb()

		            .Enqueue()
		        endif
                
		        return


