Type: AbilityComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		if (constant2 == 0)
		endif
        
		ulong local6 = 0

		ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 count = component.Count

		System.Boolean boolean = component.AddComponentData<ProjectM.AbilityState>()

		System.Boolean boolean2 = component.AddComponentData<ProjectM.Attach>(entity, local6) //(Entity entity, T componentData)
		System.Int32 1 = 1
		ProjectM.WorldType[] local13 = new ProjectM.WorldType[0]
		local13[0] = 2

		ProjectM.ConversionUtilities.StripComponentFromWorldsExcept<ProjectM.Attach>()

		System.Boolean boolean3 = .AddComponentData<ProjectM.EntityOwner>(entity, local6) //(Entity entity, T componentData)

		System.Boolean boolean4 = .AddComponentData<ProjectM.EntityCreator>(entity, local6) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.AbilityCastCondition> dynamicBuffer = .AddBuffer<ProjectM.AbilityCastCondition>(entity) //(Entity entity)
		System.Collections.Generic.List`1<ProjectM.AbilityCastCondition_Editor> abilityCastConditions = this.AbilityCastConditions

		while (local6 < )
		    ulong local19 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = abilityCastConditions._items
		    T t = _items[local6]

		    System.Int32 int32 = t.Convert()
		    System.Collections.Generic.List`1<ProjectM.AbilityCastCondition_Editor> abilityCastConditions2 = this.AbilityCastConditions
		    ulong local25 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = abilityCastConditions2._items
		    T t2 = _items2[local6]

		    Unity.Entities.DynamicBuffer`1<ProjectM.AbilityCastCondition> buffer = local25.GetBuffer<ProjectM.AbilityCastCondition>(entity) //(Entity entity)

		    System.Int32 int322 = local25.Add(entity) //(T elem)
		    System.Collections.Generic.List`1<ProjectM.AbilityCastCondition_Editor> abilityCastConditions3 = this.AbilityCastConditions
		    local6 += 1
		    local6 += 24
		endwhile
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.AbilityState>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityComponent
	System.Void .ctor()
		this.AbilityType = 1

		base..ctor()
		return


