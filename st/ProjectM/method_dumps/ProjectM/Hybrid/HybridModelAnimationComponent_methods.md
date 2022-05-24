Type: HybridModelAnimationComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelAnimationComponent
	System.Void AddComponent(Unity.Entities.World world, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.Entity hybridEntity)
		ulong local5 = 0

		System.Boolean boolean = this.HasContentErrors()

		if (boolean == False)

		    Unity.Entities.EntityManager entityManager = world.EntityManager

		    world.AddComponentObject(hybridEntity, this) //(Entity entity, Object componentData)
		    ulong local11 = 0

		    Unity.Entities.EntityManager entityManager2 = world.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Hybrid.AnimationLayerToAnimatorLayerBuffer> dynamicBuffer = world.AddBuffer<ProjectM.Hybrid.AnimationLayerToAnimatorLayerBuffer>(local11) //(Entity entity)
		    UnityEngine.Animator animator = this.Animator

		    System.Int32 layerCount = animator.layerCount

		    if (local5 < layerCount)
		        UnityEngine.Animator animator2 = this.Animator

		        System.String layerName = animator2.GetLayerName(local5) //(Int32 layerIndex)

		        [instruction error - managed method being called is null]

		        if (layerName == 0)

		            [instruction error - managed method being called is null]

		            if (layerName == 0)

		                [instruction error - managed method being called is null]

		                if (layerName == 0)

		                    [instruction error - managed method being called is null]

		                    if (layerName == 0)
                                goto INSN_184AC5D11
                            endif
		                endif
                        
		            else
		            else
		            endif
                    

		            System.Int32 int32 = layerName.Add()

		            INSN_184AC5D11:
		            UnityEngine.Animator animator3 = this.Animator
		            local5 += 1
		        endif
                

		        Unity.Entities.EntityManager entityManager3 = world.EntityManager

		        System.Boolean boolean2 = world.AddComponent<ProjectM.Hybrid.AnimatorLastState>(hybridEntity) //(Entity entity)

		        Unity.Entities.EntityManager entityManager4 = world.EntityManager

		        System.Boolean boolean3 = world.AddComponent<ProjectM.Hybrid.AnimatorNewState>(hybridEntity) //(Entity entity)
		        ulong local32 = 0

		        Unity.Entities.EntityManager entityManager5 = world.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Hybrid.AnimatorPlayAnimationBuffer> dynamicBuffer2 = world.AddBuffer<ProjectM.Hybrid.AnimatorPlayAnimationBuffer>(local32) //(Entity entity)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelAnimationComponent
	System.Boolean HasContentErrors()
		UnityEngine.Animator animator = this.Animator
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(animator, local3) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.AnimationCollection animationCollection = this.AnimationCollection
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(animationCollection, local7) //(Object x, Object y)

		    if (boolean2 == False)
		        return boolean2
		    endif
            

		    UnityEngine.GameObject gameObject = base.gameObject

		    System.String name = gameObject.name
		else

		    UnityEngine.GameObject gameObject2 = base.gameObject

		    System.String name2 = gameObject2.name
		endif
        

		System.String string = System.String.Concat("Animator is null in HybridModelAnimationComponent on ", name2) //(String str0, String str1)

		UnityEngine.GameObject gameObject3 = base.gameObject

		UnityEngine.Debug.LogError(string, gameObject3) //(Object message, Object context)
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelAnimationComponent
	System.Void Reset()

		UnityEngine.Animator componentInChildren = base.GetComponentInChildren<UnityEngine.Animator>()
		this.Animator = componentInChildren



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelAnimationComponent
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelAnimationListenerComponent> list = new System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelAnimationListenerComponent>()

		list..ctor()
		this.AnimationListeners = list
		System.Collections.Generic.List`1<MagicaCloth.BaseCloth> list2 = new System.Collections.Generic.List`1<MagicaCloth.BaseCloth>()

		list2..ctor()
		this.ToggleableCloths = list2

		base..ctor()
		return


