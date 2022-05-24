Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift_DataShared>()
		System.Boolean removeOnDamageTaken = component.RemoveOnDamageTaken

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.ControlledBy component2 = game.GetComponent<ProjectM.ControlledBy>(owner) //(Entity entity)

		ProjectM.Shapeshift component3 = game.GetComponent<ProjectM.Shapeshift>()
		ProjectM.ModifiableBool local10 = component3.IsShapeshifted

		ProjectM.Blood component4 = game.GetComponent<ProjectM.Blood>()

		if ( != local2)
		    ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		    ulong local18 = 0

		    statChangeCallbackDelegate..ctor(local18, {'OnStatChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()
		endif
        
		System.Boolean local23 = local10._BaseValue

		System.Boolean boolean = game.ApplyModification<System.Boolean, ProjectM.ModifiableBool>()

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		  = boolean.

		ProjectM.TargetDirection component5 = .GetComponent<ProjectM.TargetDirection>()
		  = component5.

		System.Boolean boolean2 = game.ApplyModification<System.Boolean, ProjectM.ModifiableBool>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift_DataShared>()

		game.SetComponentImmediate<ProjectM.Shapeshift>()

		game.SetComponentImmediate<ProjectM.Blood>()

		game.SetComponentImmediate<ProjectM.TargetDirection>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift/Server
	static System.Void OnStatChanged(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)
		ProjectM.StatType statType = statChangeEvent.StatType

		if (statType == 0)
		    ulong local4 = 0

		    if (local4 <= statChangeEvent.Change)
                goto INSN_18344B70C
            endif

		    System.Boolean isCasting = ProjectM.Scripting.Game/Abilities.IsCasting()

		    if (isCasting == False)
		    else

		        ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift_DataShared>()
		        System.Boolean removeOnDamageTaken = component.RemoveOnDamageTaken

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift_DataShared>()
		    else

		        if (statType == 1)

		            Unity.Entities.Entity owner = game.GetOwner()

		            ProjectM.Blood component2 = .GetComponent<ProjectM.Blood>()
		            ulong local14 = 0
		        endif
                

		        game.DestroyImmediate()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift/Server
	static System.Void OnCastFinished(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastEndedData& data)

		ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift_DataShared>()
		System.Boolean removeOnDamageTaken = component.RemoveOnDamageTaken

		if (removeOnDamageTaken != False)

		    game.DestroyImmediate()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift_DataShared>()
		System.Boolean removeOnDamageTaken = component.RemoveOnDamageTaken

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.TargetDirection component2 = game.GetComponent<ProjectM.TargetDirection>()
		  = component2.

		ProjectM.Velocity component3 = .GetComponent<ProjectM.Velocity>()
		  = component3.
		  = local12 * .

		System.Boolean boolean = game.ModifyModification<System.Boolean, ProjectM.ModifiableBool>()

		game.SetComponentImmediate<ProjectM.TargetDirection>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		System.Int32 80 = 80

		ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift_DataShared>()
		System.Boolean removeOnDamageTaken = component.RemoveOnDamageTaken

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.ControlledBy component2 = game.GetComponent<ProjectM.ControlledBy>(owner) //(Entity entity)

		ProjectM.Shapeshift component3 = game.GetComponent<ProjectM.Shapeshift>()

		ProjectM.Blood component4 = .GetComponent<ProjectM.Blood>()

		[instruction error - managed method being called is null]

		if (component4 != 0)

		    game.RemoveListener()
		    ulong local19 = 0
		endif
        

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableBool>()

		System.Boolean boolean2 = game.RemoveModification<ProjectM.ModifiableFloat>()

		ProjectM.TargetDirection component5 = .GetComponent<ProjectM.TargetDirection>()
		System.Single defaultRotationSpeed = component5.DefaultRotationSpeed
		  = component5.
		System.Single single = component5.ForcedDirection._Value.z

		System.Boolean boolean3 = game.RemoveModification<ProjectM.ModifiableBool>()

		game.SetComponentImmediate<ProjectM.TargetDirection>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift_DataShared>()

		game.SetComponentImmediate<ProjectM.Shapeshift>()

		game.SetComponentImmediate<ProjectM.Blood>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift/Server
	System.Void .ctor()

		base..ctor()
		return


