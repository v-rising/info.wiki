Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_BossBarrel/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local4 = 0

		statChangeCallbackDelegate..ctor(local4, {'OnDamageTaken' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_BossBarrel/Server
	static System.Void OnDamageTaken(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)
		ulong local3 = 0

		Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		ulong local5 = 0
		  = component.

		Unity.Collections.NativeList`1<ProjectM.CastResult> nativeList = .OverlappingCircleSortedClosestFirst()

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .

		    T item2 = .Item

		    System.Boolean boolean = game.TryGetComponent<ProjectM.AiPointOfInterest>()

		    if (boolean != False)

		        Unity.Collections.FixedString32 fixedString32 = Unity.Collections.FixedString32.op_Implicit()
		          = fixedString32.

		        ProjectM.Scripting.Game/SpawnChains.CreateTransitionEvent()

		        T item3 = game.Item
		        Unity.Entities.EntityManager _EntityManager = game._EntityManager

		        T item4 = .Item

		        System.String debugName = UnsafeEntityManagerUtility.GetDebugName()

		        T item5 = _EntityManager.Item

		        ProjectM.AiPointOfInterest component2 = game.GetComponent<ProjectM.AiPointOfInterest>()

		        System.String string = System.String.Format()

		        UnityEngine.Debug.Log(string) //(Object message)
		    endif
            
		    local5 += 1

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_BossBarrel/Server
	System.Void .ctor()

		base..ctor()
		return


