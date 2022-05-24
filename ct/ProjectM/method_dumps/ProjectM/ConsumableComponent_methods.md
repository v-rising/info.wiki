Type: ConsumableComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ConsumableComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager)
		ulong local3 = 0

		System.Boolean boolean = .AddComponent<ProjectM.Consumable>(entity) //(Entity entity)

		if (this.Conditions != 0)

		    Unity.Entities.DynamicBuffer`1<ProjectM.ConsumableCondition> dynamicBuffer = .AddBuffer<ProjectM.ConsumableCondition>()
		    System.Collections.Generic.List`1<ProjectM.ConsumableCondition_Editor> conditions = this.Conditions
		    ulong local7 = 0

		    while (local7 < )
		        ulong local8 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = conditions._items
		        T t = _items[local7]

		        System.Int32 int32 = t.Convert()
		        System.Collections.Generic.List`1<ProjectM.ConsumableCondition_Editor> conditions2 = this.Conditions
		        ulong local14 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = conditions2._items
		        T t2 = _items2[local7]

		        Unity.Entities.DynamicBuffer`1<ProjectM.ConsumableCondition> buffer = .GetBuffer<ProjectM.ConsumableCondition>()

		        System.Int32 int322 = .Add()
		        System.Collections.Generic.List`1<ProjectM.ConsumableCondition_Editor> conditions3 = this.Conditions
		        local7 += 1
		        local7 += 24
		    endwhile
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsumableComponent
	System.Void .ctor()

		base..ctor()
		return


