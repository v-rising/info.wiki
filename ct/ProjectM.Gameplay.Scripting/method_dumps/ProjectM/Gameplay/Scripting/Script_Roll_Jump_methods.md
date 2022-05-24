Type: Script_Roll_Jump


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Roll_Jump
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent triggerAbility = this.TriggerAbility
		System.Boolean inputIsPressed = this.InputIsPressed

		System.Int32 guidHash = triggerAbility.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Roll_Jump_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Roll_Jump
	System.Void .ctor()
		this.InputIsPressed = True

		base..ctor()
		return


