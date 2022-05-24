Type: ChangeKnockbackResistanceDuringCastComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCastComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		ProjectM.KnockbackResistanceSettings knockbackResistanceSettings = UnityEngine.Resources.Load<ProjectM.KnockbackResistanceSettings>("Settings/KnockbackResistanceSettings") //(String path)
		ProjectM.KnockbackResistanceCategory knockbackResistance = this.KnockbackResistance

		System.Boolean boolean = knockbackResistanceSettings.TryGetKnockbackResistance(knockbackResistance, local4) //(KnockbackResistanceCategory knockbackResistanceCategory, Int32& knockbackResistanceIndex)

		if (boolean == False)

		    UnityEngine.GameObject gameObject = base.gameObject

		    System.String string = System.String.Format("{0} has invalid knockback resistance, ignoring adding {1}", gameObject, "ChangeKnockbackResistanceDuringCast") //(String format, Object arg0, Object arg1)

		    UnityEngine.GameObject gameObject2 = base.gameObject

		    UnityEngine.Debug.LogError(string, gameObject2) //(Object message, Object context)
		    return
		endif
        
		ulong local16 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.ChangeKnockbackResistanceDuringCast>(entity, local4) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCastComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCastComponent
	System.Void .ctor()

		base..ctor()
		return


