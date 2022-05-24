Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Creature_SpeedBonus/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Creature_SpeedBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Creature_SpeedBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = .GetComponent<ProjectM.Blood>()

		ProjectM.Movement component3 = .GetComponent<ProjectM.Movement>()

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()
		System.Single local22 = lerpedValue * 0.3

		System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Creature_SpeedBonus_DataShared>()

		game.SetComponentImmediate<ProjectM.Movement>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Creature_SpeedBonus/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Creature_SpeedBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Creature_SpeedBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()

		ProjectM.Movement component3 = game.GetComponent<ProjectM.Movement>()
		ProjectM.ModifiableBool canMove = component3.CanMove
		ProjectM.ForcePositionData forcePositionData = component3.ForcePositionData
		ProjectM.CurveReference curveX = component3.ForcePositionData.CurveX

		System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()
		System.Single local19 = lerpedValue * 0.3

		System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()

		System.Boolean boolean = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Movement>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Creature_SpeedBonus/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		System.Int32 120 = 120

		ProjectM.Gameplay.Scripting.BloodBuff_Creature_SpeedBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Creature_SpeedBonus_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Movement component2 = game.GetComponent<ProjectM.Movement>()
		ProjectM.ModifiableBool canMove = component2.CanMove
		ProjectM.ForcePositionData forcePositionData = component2.ForcePositionData
		ProjectM.CurveReference curveX = component2.ForcePositionData.CurveX

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Creature_SpeedBonus_DataShared>()

		game.SetComponentImmediate<ProjectM.Movement>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Creature_SpeedBonus/Server
	System.Void .ctor()

		base..ctor()
		return


