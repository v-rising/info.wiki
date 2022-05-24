Type: ShowPhysicsCollidersSystem_Impl


	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.ShowPhysicsCollidersSystem_Impl
	System.Void OnUpdate()

		base.CompleteDependency()

		Unity.Physics.Authoring.ShowPhysicsColliders singleton = .GetSingleton<Unity.Physics.Authoring.ShowPhysicsColliders>()

		if (singleton == 0)

		    Unity.Entities.World world = base.World
		else
		    System.Int64 local6 = 1

		    Unity.Entities.World world2 = ProjectM.WorldUtility.FindWorld("Server", local6) //(String name, Boolean includeInactive)

		    if (world2 == 0)
                goto INSN_181E2222E
            endif
		endif
        

		ProjectM.CollisionSystem existingSystem = world2.GetExistingSystem<ProjectM.CollisionSystem>()

		if (existingSystem == 0)
            goto INSN_181E2222E
        endif

		Unity.Physics.CollisionWorld collisionWorldAndComplete = existingSystem.GetCollisionWorldAndComplete()
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.

		Unity.Entities.World world3 = base.World

		System.Boolean isEditorWorld = ProjectM.WorldUtility.IsEditorWorld(world3) //(World world)

		base.RenderWorldColliders()

		INSN_181E2222E:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.ShowPhysicsCollidersSystem_Impl
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.ShowPhysicsCollidersSystem_Impl
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Physics.Authoring.ShowPhysicsColliders>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ShowPhysicsColliders_47 = constant12
		return
		throw new System.NullReferenceException()


