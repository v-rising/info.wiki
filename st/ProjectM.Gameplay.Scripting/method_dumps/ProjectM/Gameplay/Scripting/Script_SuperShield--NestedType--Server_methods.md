Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SuperShield/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local6 = 0

		statChangeCallbackDelegate..ctor(local6, {'OnDamageTakenListener' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SuperShield/Server
	static System.Void OnDamageTakenListener(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)
		Unity.Entities.Entity entity = statChangeEvent.Entity
		System.Single change = statChangeEvent.Change

		System.String string = System.String.Format("OnDamageTakenListener {0} change: {1}", entity, entity) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SuperShield/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		  = component2.
		ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate triggerCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate()
		ulong local8 = 0

		triggerCallbackDelegate..ctor(local8, {'EnemyCloseTrigger' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.Game/Physics.SphereTrigger()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SuperShield/Server
	static System.Void LifeLeechCallback(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)
		ulong local3 = 0

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()
		Unity.Entities.Entity source = statChangeEvent.Source

		System.Boolean boolean = .HasFlag(256) //(StatChangeFlag flag)

		game.DealHealing()
		System.Single change = statChangeEvent.Change

		Unity.Entities.DestroyTag component2 = game.GetComponent<ProjectM.Buff>()

		System.String string = System.String.Format("LifeLeech health change: {0} destroyed: {1}", boolean, component2) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SuperShield/Server
	static System.Void EnemyCloseTrigger(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> hits)

		game.Destroy()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SuperShield/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		  = component2.

		Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> entitiesInSphereWithoutFilter = ProjectM.Scripting.Game/Physics.GetEntitiesInSphereWithoutFilter()

		if (entitiesInSphereWithoutFilter > 0)
		    ulong local10 = 0
		    System.Void* local11 = entitiesInSphereWithoutFilter.m_Buffer
		      = .

		    System.Boolean boolean = ProjectM.Gameplay.Scripting.Script_SuperShield.FilterEntity()

		    if (boolean != False)

		        ProjectM.EntityTypeModifiers default = ProjectM.EntityTypeModifiers.Default
		        ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		        ulong local23 = 0

		        statChangeCallbackDelegate..ctor(local23, {'LifeLeechCallback' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        ulong local24 = 0

		        game.DealDamage()
		    endif
            

		    if (boolean == False)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SuperShield/Server
	System.Void .ctor()

		base..ctor()
		return


