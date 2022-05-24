Type: SpellTargetComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.SpellTargetComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		System.Boolean isInteractableSpell = this.IsInteractableSpell
		System.Boolean disableIfNotInteractable = this.DisableIfNotInteractable

		System.Boolean boolean = .AddComponentData<ProjectM.SpellTarget>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpellTargetComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		if (constant1 == 0)
		endif
        

		syncedCollection.Include<ProjectM.SpellTarget>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)

		ProjectM.TeamComponent component = base.GetComponent<ProjectM.TeamComponent>()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local4) //(Object x, Object y)

		if (boolean == False)
            goto INSN_181E33906
        endif

		syncedCollection.Include<ProjectM.Team>(this) //(StunlockBehaviour componentSource)

		INSN_181E33906:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpellTargetComponent
	System.Void .ctor()
		this.DisableIfNotInteractable = True

		base..ctor()
		return


