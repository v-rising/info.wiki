Type: BuffableComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.BuffableComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.KnockbackResistanceSettings knockbackResistanceSettings = UnityEngine.Resources.Load<ProjectM.KnockbackResistanceSettings>("Settings/KnockbackResistanceSettings") //(String path)

		System.Boolean boolean = knockbackResistanceSettings.TryGetKnockbackResistance()

		if (boolean == False)

		    UnityEngine.GameObject gameObject = base.gameObject

		    System.String string = System.String.Format("{0} has invalid knockback resistance, ignoring adding {1}", gameObject, "Buffable") //(String format, Object arg0, Object arg1)

		    UnityEngine.GameObject gameObject2 = base.gameObject

		    UnityEngine.Debug.LogError(string, gameObject2) //(Object message, Object context)
		    return
		endif
        

		ProjectM.ModifiableInt modifiableInt = ProjectM.ModifiableInt.Create()
		System.UInt16 _Identifier = modifiableInt._Identifier
		ProjectM.BuffCategoryFlag uniqueBuffCategories = this.UniqueBuffCategories

		System.Boolean boolean2 = .AddComponentData<ProjectM.Buffable>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffableComponent
	System.Void .ctor()
		this.UniqueBuffCategories = 4104

		base..ctor()
		return


