Type: StartConversionWorldLoggingSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StartConversionWorldLoggingSystem
	System.Void OnUpdate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionConversionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionConversionSystem>()

		if (existingSystem.SilentConversion == False)
		    ProjectM.Shared.Systems.StartConversionWorldLoggingSystem/<>c__DisplayClass0_0 enumeratorInstance = new ProjectM.Shared.Systems.StartConversionWorldLoggingSystem/<>c__DisplayClass0_0()

		    enumeratorInstance..ctor()
		    ulong local8 = 0
		    System.Int32 3 = 3

		    ..ctor()
		    enumeratorInstance.hasLogged = local8

		    Unity.Entities.EntityQueryBuilder entities = .Entities
		    System.Int32 112 = 112
		      = entities.
		      = entities.
		      = entities.
		      = entities.

		    ..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    .ForEach<UnityEngine.Transform>()
		    throw new System.MissingMethodException()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StartConversionWorldLoggingSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StartConversionWorldLoggingSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


