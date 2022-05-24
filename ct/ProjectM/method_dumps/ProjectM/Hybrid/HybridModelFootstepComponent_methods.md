Type: HybridModelFootstepComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelFootstepComponent
	System.Void AddComponent(Unity.Entities.World world, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.Entity hybridEntity)
		this._World = world

		Unity.Entities.EntityManager entityManager = world.EntityManager

		ProjectM.Hybrid.HybridModel componentData = .GetComponentData<ProjectM.Hybrid.HybridModel>()
		this._Entity = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelFootstepComponent
	System.Void OnFootstep(System.Int32 index)
		Unity.Entities.World _World = this._World

		if (_World != 0)

		    System.Boolean isCreated = _World.IsCreated

		    if (isCreated != False)
		        ulong local6 = 0

		        System.Single time = UnityEngine.Time.time
		        System.Single footstepCooldown = this.FootstepCooldown

		        if (time > footstepCooldown)
		            ulong local9 = 0

		            System.Single time2 = UnityEngine.Time.time
		            Unity.Entities.World _World2 = this._World
		            this._LastFootstepTime = time2

		            Unity.Entities.EntityManager entityManager = _World2.EntityManager

		            Unity.Entities.Entity entity = .CreateEntity()
		            Unity.Entities.World _World3 = this._World
		            ulong local17 = 0

		            Unity.Entities.EntityManager entityManager2 = _World3.EntityManager
		            Unity.Entities.Entity _Entity = this._Entity

		            System.Boolean boolean = .HasComponent<Unity.Transforms.Translation>(_Entity) //(Entity entity)

		            if (boolean != False)
		                Unity.Entities.World _World4 = this._World

		                Unity.Entities.EntityManager entityManager3 = _World4.EntityManager

		                Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		                  = componentData.
		            else
		            endif
                    
		            Unity.Entities.World _World5 = this._World
		            Unity.Entities.Entity _Entity2 = this._Entity

		            Unity.Entities.EntityManager entityManager4 = _World5.EntityManager

		            System.Boolean boolean2 = .AddComponentData<ProjectM.FootstepEvent>()
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelFootstepComponent
	System.Void .ctor()

		base..ctor()
		return


