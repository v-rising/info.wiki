Type: DefaultActionsComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultActionsComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.DefaultAction> dynamicBuffer = .AddBuffer<ProjectM.DefaultAction>()
		System.Collections.Generic.List`1<ProjectM.PrefabGuidComponent> defaultActionsList = this.DefaultActionsList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Int32 index = local4.Index

		    System.Int32 int32 = .Add(index) //(T elem)
		endif
        

		.Dispose()

		if (local15 != 0)
            goto INSN_182421823
        endif
		return
		throw new System.NullReferenceException()

		INSN_182421823:



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultActionsComponent
	System.Void .ctor()

		base..ctor()
		return


