Type: SpawnChainTransitionEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionEvent
	System.Boolean Equals(System.Object obj)
		  = this.
		ProjectM.SpawnChainData/TransitionId secondaryTransitionId = this.SecondaryTransitionId
		  = this.
		Unity.Entities.Entity spawnChain = this.SpawnChain
		System.Int32 fromSpawnChainElementIndex = this.FromSpawnChainElementIndex

		System.Boolean boolean = Equality.StandardEquals<ProjectM.SpawnChainTransitionEvent>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionEvent
	System.Boolean Equals(ProjectM.SpawnChainTransitionEvent other)
		  = other.

		[instruction error - managed method being called is null]

		if ( != 0)
		      = other.

		    [instruction error - managed method being called is null]

		    if ( != 0)

		        System.Boolean boolean = .Equals()

		        if (boolean != False)

		            System.Boolean boolean2 = .Equals()

		            if (boolean2 != False)

		                [instruction error - managed method being called is null]

		                if (boolean2 != False)

		                    [instruction error - managed method being called is null]
		                else
		                    ulong local17 = 0
		                endif
                        
		                return local17



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionEvent
	System.Int32 GetHashCode()

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		Unity.Entities.Entity spawnChain = this.SpawnChain
		Unity.Entities.Entity fromSpawnChainChild = this.FromSpawnChainChild

		[instruction error - managed method being called is null]
		System.Int64 local6 = constant2 * 31
		local6 += 
		System.Int64 local7 = local6 * 31
		local7 += spawnChain
		System.Int64 local8 = local7 * 31
		local8 += fromSpawnChainChild
		System.Int64 local9 = local8 * 31
		 += local9
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionEvent
	static System.Void CreateTransitionEvent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity spawnChainEntity, Unity.Collections.FixedString32 transitionId, Unity.Collections.FixedString32 secondaryTransitionId)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent<ProjectM.SpawnChainData/ActiveChildElement>(spawnChainEntity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.SpawnChainChild>(spawnChainEntity) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_180BD6A46
            endif

		    ProjectM.SpawnChainChild componentData = .GetComponentData<ProjectM.SpawnChainChild>(spawnChainEntity) //(Entity entity)
		endif
        

		System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.SpawnChainData/ActiveChildElement>()

		if (boolean3 == False)
            goto INSN_180BD6A46
        endif
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnChainTransitionEvent>()
		ulong local11 = 0
		local9[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local9) //(ComponentType[] types)
		  = secondaryTransitionId.
		  = transitionId.

		local4.SetComponentData<ProjectM.SpawnChainTransitionEvent>(entity, local11) //(Entity entity, T componentData)

		INSN_180BD6A46:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionEvent
	static System.Void CreateTransitionEvent(Unity.Entities.EntityCommandBuffer spawnBuffer, Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnChainData/ActiveChildElement> getActiveChildElement, Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnChainChild> getSpawnChainChild, Unity.Entities.Entity spawnChainEntity, Unity.Collections.FixedString32 transitionId, Unity.Collections.FixedString32 secondaryTransitionId)

		System.Boolean boolean = getActiveChildElement.HasComponent(spawnChainEntity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = getSpawnChainChild.HasComponent(spawnChainEntity) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_180BD6C6E
            endif

		    T item = .Item
		      = .
		endif
        

		System.Boolean boolean3 = getActiveChildElement.HasComponent(spawnChainEntity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_180BD6C6E
        endif

		T item2 = .Item
		  = .

		Unity.Entities.Entity entity = spawnBuffer.CreateEntity()

		spawnBuffer.AddComponent<ProjectM.SpawnChainTransitionEvent>()

		INSN_180BD6C6E:
		return


