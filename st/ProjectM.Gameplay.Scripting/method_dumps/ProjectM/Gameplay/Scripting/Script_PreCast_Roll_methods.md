Type: Script_PreCast_Roll


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PreCast_Roll
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent rollAbility = this.RollAbility
		ulong local5 = 0
		System.Boolean inputIsPressed = this.InputIsPressed

		System.Int32 guidHash = rollAbility.GuidHash
		ProjectM.PrefabGuidComponent jumpAbility = this.JumpAbility

		System.Int32 guidHash2 = jumpAbility.GuidHash
		System.Single jumpTriggerTimer = this.JumpTriggerTimer

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_PreCast_Roll_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PreCast_Roll
	System.Void .ctor()
		this.InputIsPressed = True

		base..ctor()
		return


