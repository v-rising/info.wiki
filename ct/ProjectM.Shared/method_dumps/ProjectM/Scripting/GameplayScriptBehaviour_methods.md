Type: GameplayScriptBehaviour


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameplayScriptBehaviour
	System.Void Unity.Entities.IConvertGameObjectToEntity.Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		this.Convert()

		System.Boolean boolean = .HasComponent<ProjectM.Scripting.HashedTypesBuffer>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.Scripting.HashedTypesBuffer> dynamicBuffer = .AddBuffer<ProjectM.Scripting.HashedTypesBuffer>()

		    ProjectM.Scripting.GameplayScriptBehaviour[] componentsInChildren = base.GetComponentsInChildren<ProjectM.Scripting.GameplayScriptBehaviour>()
		    ulong local9 = 0
		    System.Int32 length = componentsInChildren.Length
		    ProjectM.Scripting.GameplayScriptBehaviour gameplayScriptBehaviour = componentsInChildren[local9]

		    System.Type type = gameplayScriptBehaviour.GetType()

		    System.String fullName = type.FullName

		    System.Int32 int32 = ProjectM.MurMurHash3.Hash(fullName) //(String text)

		    System.Int32 int322 = .Add(int32) //(T elem)
		    local9 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameplayScriptBehaviour
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameplayScriptBehaviour
	System.Void .ctor()

		base..ctor()
		return


