Type: BuildTerritoryMinimapMeshsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.BuildTerritoryMinimapMeshsJob
	System.Void Execute(System.Int32 i)
		ulong local2 = 0

		T item = .Item

		System.Boolean isGrouped = this.IsGrouped()

		if (isGrouped == False)
		    System.Int32 currentMeshGroupIndex = this.CurrentMeshGroupIndex
		    currentMeshGroupIndex += 1
		    this.CurrentMeshGroupIndex = currentMeshGroupIndex

		    Unity.Entities.Entity item2 = .Item

		    T item3 = .Item

		    T item4 = .Item
		      = .
		      = .
		      = .

		    T item5 = .Item
		      = .

		    this.AddSelfAndNeighbours()

		    this.Add()

		    Unity.Entities.Entity item6 = .Item

		    .Add()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.BuildTerritoryMinimapMeshsJob
	System.Void AddSelfAndNeighbours(Unity.Entities.Entity selfEntity, ProjectM.CastleBuilding.MinimapMeshGroup& meshGroup, ProjectM.CastleBuilding.TerritoryTile& territoryTile, ProjectM.CastleBuilding.CastleFloor& castleFloor, Unity.Transforms.Translation& translation)
		ulong local6 = 0

		System.Boolean boolean = .HasComponent(selfEntity) //(Entity entity)

		if (boolean == False)

		    System.Boolean isGrouped = this.IsGrouped(territoryTile) //(TerritoryTile& territoryTile)

		    if (isGrouped == False)

		        .Add()

		        .Add()
		        ulong local10 = 0
		        Unity.Entities.Entity sideMeshEntity = territoryTile.SideMeshEntity

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		        ulong local13 = 0

		        if (isGrouped != False)

		            System.Boolean boolean2 = .HasComponent(sideMeshEntity) //(Entity entity)

		            if (boolean2 != False)

		                System.Boolean boolean3 = .HasComponent(sideMeshEntity) //(Entity entity)

		                if (boolean3 != False)

		                    T item = .Item

		                    T item2 = .Item
		                      = .
		                      = .
		                      = .

		                    T item3 = .Item
		                      = .

		                    this.AddSelfAndNeighbours()
		                endif
                        
		                  = territoryTile.
		                ulong local21 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (isGrouped == False)
                            goto INSN_184BDAA30
                        endif

		                System.Boolean boolean4 = .HasComponent(sideMeshEntity) //(Entity entity)

		                if (boolean4 == False)
                            goto INSN_184BDAA30
                        endif

		                System.Boolean boolean5 = .HasComponent(sideMeshEntity) //(Entity entity)

		                if (boolean5 == False)
                            goto INSN_184BDAA30
                        endif

		                T item4 = .Item

		                T item5 = .Item
		                  = .
		                  = .
		                  = .

		                T item6 = .Item
		                  = .

		                this.AddSelfAndNeighbours()

		                INSN_184BDAA30:
		                  = territoryTile.
		                ulong local30 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (constant55 == 0)
                            goto INSN_184BDAB57
                        endif

		                System.Boolean boolean6 = .HasComponent(sideMeshEntity) //(Entity entity)

		                if (boolean6 == False)
                            goto INSN_184BDAB57
                        endif

		                System.Boolean boolean7 = .HasComponent(sideMeshEntity) //(Entity entity)

		                if (boolean7 == False)
                            goto INSN_184BDAB57
                        endif

		                T item7 = .Item

		                T item8 = .Item
		                  = .
		                  = .
		                  = .

		                T item9 = .Item
		                  = .

		                this.AddSelfAndNeighbours()

		                INSN_184BDAB57:
		                  = territoryTile.
		                ulong local39 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (constant73 == 0)
                            goto INSN_184BDAC89
                        endif

		                System.Boolean boolean8 = .HasComponent(sideMeshEntity) //(Entity entity)

		                if (boolean8 == False)
                            goto INSN_184BDAC89
                        endif

		                System.Boolean boolean9 = .HasComponent(sideMeshEntity) //(Entity entity)

		                if (boolean9 == False)
                            goto INSN_184BDAC89
                        endif

		                T item10 = .Item

		                T item11 = .Item
		                  = .
		                  = .
		                  = .

		                T item12 = .Item
		                  = .

		                this.AddSelfAndNeighbours()

		                INSN_184BDAC89:
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.BuildTerritoryMinimapMeshsJob
	System.Boolean IsGrouped(ProjectM.CastleBuilding.TerritoryTile& territoryTile)
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.TerritoryTile> meshGroupTileData = this.MeshGroupTileData

		System.Boolean boolean = Unity.Collections.NativeArrayExtensions.Contains<ProjectM.CastleBuilding.TerritoryTile, ProjectM.CastleBuilding.TerritoryTile>()
		return boolean


