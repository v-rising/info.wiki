Type: ForceCastOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ForceCastOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.PrefabGuidComponent forceCastAbility = this.ForceCastAbility
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(forceCastAbility, local7) //(Object x, Object y)

		if (boolean == False)

		    base.ConvertEventIds()
		    ProjectM.PrefabGuidComponent forceCastAbility2 = this.ForceCastAbility

		    System.Int32 guidHash = forceCastAbility2.GuidHash
		    ProjectM.ForceCastTarget target = this.Target

		    System.Boolean boolean2 = .HasComponent<ProjectM.ForceCastOnGameplayEvent>(entity) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.ForceCastOnGameplayEvent> buffer = .GetBuffer<ProjectM.ForceCastOnGameplayEvent>()
		    else

		        Unity.Entities.DynamicBuffer`1<ProjectM.ForceCastOnGameplayEvent> dynamicBuffer = .AddBuffer<ProjectM.ForceCastOnGameplayEvent>()
		    endif
            

		    System.Int32 int32 = .Add(local4) //(T elem)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ForceCastOnGameplayEventAuthoring
	System.String GetHeaderName()
		ProjectM.PrefabGuidComponent forceCastAbility = this.ForceCastAbility
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(forceCastAbility, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.PrefabGuidComponent forceCastAbility2 = this.ForceCastAbility

		    System.String name = forceCastAbility2.name
		else
		endif
        

		System.String string = System.String.Concat("Apply Knockback (", "NO ABILITY", ")") //(String str0, String str1, String str2)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ForceCastOnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


