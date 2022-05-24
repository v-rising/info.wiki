Type: DealDamageEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.DealDamageEvent
	System.Void .ctor(Unity.Entities.Entity target, ProjectM.MainDamageType mainType, System.Single mainFactor, System.Single resourceFactor, System.Single siegeFactor, System.Single resourceModifier, ProjectM.EntityTypeModifiers materialModifiers, Unity.Entities.Entity source, System.Single rawDamage, System.Single rawDamagePercent, System.Single modifier, System.Int32 dealDamageFlags)
		this.ResourceFactor = 0
		this.ResourceModifier = 0
		this.Target = target
		this.SiegeFactor = 0
		this.MainType = mainType
		this.MaterialModifiers = 0
		this.MaterialModifiers.Beast = 0
		this.MaterialModifiers.ReinforcedStructure = 0
		this.MaterialModifiers.Wood = 0
		this.SpellSource = 0
		this.MaterialModifiers.VBlood = 0
		this.DealDamageFlags = 0
		this.RawDamage = 0
		this.Modifier = 0
		this.MainFactor = mainFactor
		this.RawDamagePercent = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DealDamageEvent
	System.Boolean HasFlag(ProjectM.DealDamageFlag flag)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.DealDamageEvent
	static Unity.Entities.Entity CreateDealDamageEvent(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity entity, ProjectM.DealDamageParameters parameters, Unity.Entities.Entity source, System.Single modifier)
		ulong local10 = 0
		System.Single rawDamagePercent = parameters.RawDamagePercent

		if (rawDamagePercent <= local10)
		    System.Single rawDamageValue = parameters.RawDamageValue

		    if (rawDamageValue <= local10)
		        System.Single siegeFactor = parameters.SiegeFactor
		        local41 = siegeFactor
		        local46 = siegeFactor
		        local51 = siegeFactor
		        System.Single lightArmor = parameters.MaterialModifiers.LightArmor

		        Unity.Entities.Entity entity = ProjectM.DealDamageEvent.CreateDealDamageEvent()
		    else
		        System.Single siegeFactor2 = parameters.SiegeFactor
		        local85 = siegeFactor2
		        local88 = siegeFactor2
		        local94 = siegeFactor2
		        System.Single massiveResource = parameters.MaterialModifiers.MassiveResource
		        local99 = siegeFactor2
		        local103 = siegeFactor2
		        System.Single siegeAltar = parameters.MaterialModifiers.SiegeAltar

		        Unity.Entities.Entity entity2 = ProjectM.DealDamageEvent.CreateDealDamageEvent()
		    endif
            
		    return entity2



	Generated Pseudocode:

	Declaring Type: ProjectM.DealDamageEvent
	static Unity.Entities.Entity CreateDealDamageEvent(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity entity, ProjectM.MainDamageType mainType, System.Single mainFactor, System.Single resourceFactor, System.Single siegeFactor, System.Single resourceModifier, ProjectM.EntityTypeModifiers materialModifier, Unity.Entities.Entity source, System.Single rawDamage, System.Single rawDamagePercentage, System.Single modifier, System.Int32 dealDamageFlags)
		System.Int32 local13 = mainType.value__

		Unity.Entities.Entity entity = commandBuffer.CreateEntity()
		  = entity.
		  = entity.
		  = entity.
		  = entity.

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.DealDamageEvent
	static Unity.Entities.Entity CreateDealDamageEvent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.DealDamageParameters parameters, Unity.Entities.Entity source, System.Single modifier)
		ulong local10 = 0
		System.Single rawDamageValue = parameters.RawDamageValue

		if (rawDamageValue <= local10)
		    System.Single rawDamagePercent = parameters.RawDamagePercent

		    if (rawDamagePercent <= local10)
		        System.Single siegeFactor = parameters.SiegeFactor
		        local41 = siegeFactor
		        local46 = siegeFactor
		        local51 = siegeFactor
		        System.Single lightArmor = parameters.MaterialModifiers.LightArmor

		        Unity.Entities.Entity entity = ProjectM.DealDamageEvent.CreateDealDamageEvent()
		    else
		        System.Single siegeFactor2 = parameters.SiegeFactor
		        local85 = siegeFactor2
		        local88 = siegeFactor2
		        local94 = siegeFactor2
		        System.Single massiveResource = parameters.MaterialModifiers.MassiveResource
		        local99 = siegeFactor2
		        local103 = siegeFactor2
		        System.Single siegeAltar = parameters.MaterialModifiers.SiegeAltar

		        Unity.Entities.Entity entity2 = ProjectM.DealDamageEvent.CreateDealDamageEvent()
		    endif
            
		    return entity2



	Generated Pseudocode:

	Declaring Type: ProjectM.DealDamageEvent
	static Unity.Entities.Entity CreateDealDamageEvent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.MainDamageType mainType, System.Single mainFactor, System.Single resourceFactor, System.Single siegeFactor, System.Single resourceModifier, ProjectM.EntityTypeModifiers materialModifier, Unity.Entities.Entity source, System.Single rawDamage, System.Single rawDamagePercent, System.Single modifier, System.Int32 dealDamageFlags)
		System.Int32 local13 = mainType.value__

		Unity.Entities.Entity entity = .CreateEntity()
		  = entity.
		  = entity.
		  = entity.
		  = entity.

		System.Boolean boolean = .AddComponentData<ProjectM.DealDamageEvent>()
		return entity


