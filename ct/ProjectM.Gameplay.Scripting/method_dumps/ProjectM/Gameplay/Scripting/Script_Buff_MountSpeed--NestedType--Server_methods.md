Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_MountSpeed/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Buff_MountSpeed_DataShared component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_MountSpeed_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Mounter component2 = game.GetComponent<ProjectM.Mounter>()
		System.Single _Value = component2.Acceleration._Value
		System.UInt16 _Identifier = component2.GallopMaxSpeedMultiplier._Identifier

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_MountSpeed_DataShared>()

		game.SetComponentImmediate<ProjectM.Mounter>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_MountSpeed/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		System.Int32 108 = 108

		ProjectM.Gameplay.Scripting.Script_Buff_MountSpeed_DataShared component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_MountSpeed_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Mounter component2 = game.GetComponent<ProjectM.Mounter>()
		System.Single _Value = component2.Acceleration._Value
		ProjectM.ModifiableFloat gallopMaxSpeed = component2.GallopMaxSpeed
		System.Single degallopSpeedThreshold = component2.DegallopSpeedThreshold
		System.UInt16 _Identifier = component2.TurnRate._Identifier

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_MountSpeed_DataShared>()

		game.SetComponentImmediate<ProjectM.Mounter>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_MountSpeed/Server
	System.Void .ctor()

		base..ctor()
		return


