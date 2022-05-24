Type: UpdateTerritoryRelationsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationsJob
	System.Void Execute(System.Int32 i)

		Unity.Entities.Entity item = .Item
		Unity.Entities.Entity localPlayerEntity = this.LocalPlayerEntity

		System.Boolean isAllies = .IsAllies(item, localPlayerEntity) //(Entity selfEntity, Entity targetEntity)
		System.Boolean local7 = isAllies != False

		Unity.Entities.Entity item2 = .Item

		this.UpdateAllegiance()

		.Add()

		.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationsJob
	System.Void UpdateAllegiance(Unity.Entities.Entity entity, System.Single allyValue)

		System.Boolean isUpdated = this.IsUpdated()

		if (isUpdated == False)

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        System.Boolean boolean2 = this.HasComponent()

		        if (boolean2 != False)

		            T item = .Item

		            .SetComponent<ProjectM.Presentation.ShaderProperty_IsAlly>()

		            .SetComponent<ProjectM.Presentation.ShaderProperty_IsAlly>()

		            .Add()

		            T item2 = .Item
		            ulong local11 = 0
		              = .
		              = .

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (item2 != 0)

		                this.UpdateAllegiance()
		            endif
                    
		            ulong local16 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (item2 == 0)
                        goto INSN_18230AEDE
                    endif

		            this.UpdateAllegiance()

		            INSN_18230AEDE:
		            ulong local19 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (item2 == 0)
                        goto INSN_18230AF0D
                    endif

		            this.UpdateAllegiance()

		            INSN_18230AF0D:
		            ulong local22 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (item2 == 0)
                        goto INSN_18230AF3C
                    endif

		            this.UpdateAllegiance()
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationsJob
	System.Boolean IsUpdated(Unity.Entities.Entity& entity)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> updatedEntities = this.UpdatedEntities

		System.Boolean boolean = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()
		return boolean


