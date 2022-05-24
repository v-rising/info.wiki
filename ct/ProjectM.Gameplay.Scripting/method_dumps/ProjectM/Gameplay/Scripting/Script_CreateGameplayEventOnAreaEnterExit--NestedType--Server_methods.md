Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit_DataServer>()

		if (boolean != False)

		    if (local2 != 0)
		        ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate onDeathDelegate = new ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate()
		        ulong local6 = 0

		        onDeathDelegate..ctor(local6, {'Death' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        ProjectM.Scripting.ListenerId listenerId = game.AddOnDeathListener()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetBuffer<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit_Entry>()

		if (boolean != False)

		    System.Boolean boolean2 = game.TryGetBuffer<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit_Entry>()

		    if (boolean2 != False)

		        Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		          = component.

		        Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInSphere = ProjectM.Scripting.Game/Physics.GetEntitiesInSphere()

		        System.Int32 length = .Length
		        System.Int64 local12 = 1
		        length -= local12

		        if ( > 0)
		            System.Int64 local14 = 1

		            ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit_Entry item = .Item

		            [instruction error - managed method being called is null]
		            local12 -= local14

		            if (item == 0)

		                if (local14 != 0)
                            goto INSN_183458A2E
                        endif
		            endif
                    

		            ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit_Entry item2 = .Item

		            ProjectM.EntityOwner component2 = game.GetComponent<ProjectM.EntityOwner>()

		            Unity.Transforms.Translation component3 = game.GetComponent<Unity.Transforms.Translation>()
		              = component3.

		            Unity.Transforms.Translation component4 = game.GetComponent<Unity.Transforms.Translation>()
		              = component4.

		            Unity.Transforms.Rotation component5 = game.GetComponent<Unity.Transforms.Rotation>()

		            game.CreateGameplayEvent()

		            .RemoveAt(length) //(Int32 index)

		            INSN_183458A2E:
		            System.Int64 local25 = 1

		            Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInSphere2 = ProjectM.Scripting.Game/Physics.GetEntitiesInSphere()

		            if (entitiesInSphere2 <= 0)
                        goto INSN_183458C74
                    endif
		            System.Void* local33 = entitiesInSphere2.m_Buffer
		            ulong local35 = 0

		            System.Int32 length2 = .Length

		            if (length2 <= 0)
                        goto INSN_183458B31
                    endif

		            ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit_Entry item3 = .Item

		            [instruction error - managed method being called is null]
		            local35 += 1

		            System.Int32 length3 = .Length

		            if (local25 != 0)
                        goto INSN_183458C61
                    endif

		            INSN_183458B31:

		            ProjectM.CanFly component6 = game.GetComponent<Unity.Transforms.Rotation>(local35) //(Entity entity)

		            if (component6 == 0)
                        goto INSN_183458B82
                    endif

		            ProjectM.CanFly component7 = game.GetComponent<ProjectM.CanFly>()

		            System.Boolean boolean3 = ProjectM.ModifiableBool.op_Implicit()

		            if (boolean3 != False)
                        goto INSN_183458C61
                    endif

		            INSN_183458B82:

		            System.Int32 int32 = .Add(local35) //(T elem)

		            ProjectM.EntityOwner component8 = game.GetComponent<ProjectM.EntityOwner>()

		            Unity.Transforms.Translation component9 = game.GetComponent<Unity.Transforms.Translation>()
		              = component9.

		            Unity.Transforms.Translation component10 = game.GetComponent<Unity.Transforms.Translation>()
		              = component10.

		            Unity.Transforms.Rotation component11 = game.GetComponent<Unity.Transforms.Rotation>()

		            game.CreateGameplayEvent()

		            INSN_183458C61:
		            length += 20

		            if (boolean3 != False)
                        goto INSN_183458AC0
                    endif

		            INSN_183458C74:
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetBuffer<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit_Entry>()

		if (boolean != False)

		    System.Boolean boolean2 = game.TryGetBuffer<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit_Entry>()

		    if (boolean2 != False)

		        System.Int32 length = .Length
		        ulong local6 = 0

		        ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit_Entry item = .Item

		        ProjectM.EntityOwner component = game.GetComponent<ProjectM.EntityOwner>()

		        Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		          = component2.

		        Unity.Transforms.Translation component3 = .GetComponent<Unity.Transforms.Translation>()
		          = component3.

		        Unity.Transforms.Rotation component4 = .GetComponent<Unity.Transforms.Rotation>()

		        game.CreateGameplayEvent()

		        .RemoveAt(length) //(Int32 index)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit/Server
	static System.Void Death(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetBuffer<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit_Entry>()

		if (boolean != False)

		    System.Boolean boolean2 = game.TryGetBuffer<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit_Entry>()

		    if (boolean2 != False)

		        System.Int32 length = .Length
		        ulong local6 = 0

		        ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit_Entry item = .Item

		        ProjectM.EntityOwner component = game.GetComponent<ProjectM.EntityOwner>()

		        Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		          = component2.

		        Unity.Transforms.Translation component3 = .GetComponent<Unity.Transforms.Translation>()
		          = component3.

		        Unity.Transforms.Rotation component4 = .GetComponent<Unity.Transforms.Rotation>()

		        game.CreateGameplayEvent()

		        .RemoveAt(length) //(Int32 index)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit/Server
	System.Void .ctor()

		base..ctor()
		return


