Type: ShapeshiftComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ShapeshiftComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create()
		System.Boolean local9 = modifiableBool._BaseValue

		System.Boolean boolean = .AddComponentData<ProjectM.Shapeshift>()

		Unity.Entities.DynamicBuffer`1<ProjectM.ShapeshiftAbility> dynamicBuffer = .AddBuffer<ProjectM.ShapeshiftAbility>()
		System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>> weakShapeshiftList = this.WeakShapeshiftList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 != False)

		    [instruction error - managed method being called is null]

		    System.Int32 int32 = .Add(boolean2) //(T elem)
		endif
        

		.Dispose()

		if (local19 != 0)
            goto INSN_1848DDCF5
        endif
		return
		throw new System.NullReferenceException()

		INSN_1848DDCF5:



	Generated Pseudocode:

	Declaring Type: ProjectM.ShapeshiftComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Shapeshift>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShapeshiftComponent
	System.Void .ctor()

		base..ctor()
		return


