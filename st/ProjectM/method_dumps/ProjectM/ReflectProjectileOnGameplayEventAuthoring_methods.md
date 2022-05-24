Type: ReflectProjectileOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectProjectileOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		base.ConvertEventIds()
		ProjectM.ReflectProjectileType reflectType = this.ReflectType

		System.Boolean boolean = .HasComponent<ProjectM.ReflectProjectileOnGameplayEvent>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.ReflectProjectileOnGameplayEvent> dynamicBuffer = .AddBuffer<ProjectM.ReflectProjectileOnGameplayEvent>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.ReflectProjectileOnGameplayEvent> buffer = .GetBuffer<ProjectM.ReflectProjectileOnGameplayEvent>()
		endif
        

		System.Int32 int32 = .Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectProjectileOnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


