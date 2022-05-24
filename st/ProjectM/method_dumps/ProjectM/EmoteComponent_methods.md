Type: EmoteComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.EmoteComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create()
		System.Boolean local9 = modifiableBool._BaseValue

		System.Boolean boolean = .AddComponentData<ProjectM.Emoter>()

		Unity.Entities.DynamicBuffer`1<ProjectM.EmoteAbility> dynamicBuffer = .AddBuffer<ProjectM.EmoteAbility>()
		System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>> weakEmoteList = this.WeakEmoteList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 != False)

		    [instruction error - managed method being called is null]

		    System.Int32 int32 = .Add(boolean2) //(T elem)
		endif
        

		.Dispose()

		if (local19 != 0)
            goto INSN_184A33935
        endif
		return
		throw new System.NullReferenceException()

		INSN_184A33935:



	Generated Pseudocode:

	Declaring Type: ProjectM.EmoteComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Emoter>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EmoteComponent
	System.Void .ctor()

		base..ctor()
		return


