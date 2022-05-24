Type: NameableInteractableComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.NameableInteractableComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString64.
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		System.Boolean onlyAllyRename = this.OnlyAllyRename
		System.Boolean onlyAllySee = this.OnlyAllySee

		System.Boolean boolean = .AddComponentData<ProjectM.NameableInteractable>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.NameableInteractableComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.NameableInteractable>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.NameableInteractableComponent
	System.Void .ctor()

		base..ctor()
		return


