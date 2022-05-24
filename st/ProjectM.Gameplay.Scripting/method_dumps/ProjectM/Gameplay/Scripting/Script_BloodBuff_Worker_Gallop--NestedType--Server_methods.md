Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_Gallop/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Worker_Gallop_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Worker_Gallop_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = .GetComponent<ProjectM.Blood>()
		local8 = local9

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		ProjectM.Mounter component3 = .GetComponent<ProjectM.Mounter>()

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Worker_Gallop_DataShared>()

		game.SetComponentImmediate<ProjectM.Mounter>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_Gallop/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Worker_Gallop_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Worker_Gallop_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()

		ProjectM.Mounter component3 = game.GetComponent<ProjectM.Mounter>()
		System.Single _Value = component3.Acceleration._Value
		ProjectM.ModifiableFloat gallopMaxSpeed = component3.GallopMaxSpeed
		System.Single degallopSpeedThreshold = component3.DegallopSpeedThreshold

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()

		System.Boolean boolean = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Mounter>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_Gallop/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		System.Int32 108 = 108

		ProjectM.Gameplay.Scripting.BloodBuff_Worker_Gallop_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Worker_Gallop_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Mounter component2 = game.GetComponent<ProjectM.Mounter>()
		System.Single _Value = component2.Acceleration._Value
		ProjectM.ModifiableFloat gallopMaxSpeed = component2.GallopMaxSpeed
		System.Single degallopSpeedThreshold = component2.DegallopSpeedThreshold

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Worker_Gallop_DataShared>()

		game.SetComponentImmediate<ProjectM.Mounter>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_Gallop/Server
	System.Void .ctor()

		base..ctor()
		return


