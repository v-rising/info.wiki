Type: HybridRagdollComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.HybridRagdollComponent
	System.Void AddComponent(Unity.Entities.World world, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.Entity hybridEntity)
		ulong local4 = 0

		System.Boolean boolean = this.HasContentErrors()

		if (boolean == False)
		    ProjectM.RagdollDriverComponent ragdollDriver = this.RagdollDriver

		    ProjectM.PrefabGuidComponent component = ragdollDriver.GetComponent<ProjectM.PrefabGuidComponent>()

		    System.Int32 guidHash = component.GuidHash

		    System.Boolean boolean2 = prefabLookupMap.TryGetValue()

		    if (boolean2 == False)
                goto INSN_18295B735
            endif

		    Unity.Entities.EntityManager entityManager = world.EntityManager

		    System.Boolean boolean3 = .AddComponentData<ProjectM.HybridRagdoll>(hybridEntity, local4) //(Entity entity, T componentData)

		    Unity.Entities.EntityManager entityManager2 = world.EntityManager

		    .AddComponentObject(hybridEntity, this) //(Entity entity, Object componentData)
		endif
        
		return

		INSN_18295B735:

		System.String name = .name

		System.String string = System.String.Format("{0} targets HybridRagdoll with Ragdoll PrefabGUID {1} which could not be found.", name, name) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridRagdollComponent
	System.Boolean HasContentErrors()
		UnityEngine.Animator animator = this.Animator
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(animator, local3) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.RagdollDriverComponent ragdollDriver = this.RagdollDriver
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(ragdollDriver, local7) //(Object x, Object y)

		    if (boolean2 == False)
		        UnityEngine.Transform[] boneTransforms = this.BoneTransforms
		        ulong local10 = 0
		        System.Int32 length = boneTransforms.Length

		        if (local10 < length)
		            UnityEngine.Transform transform = boneTransforms[local10]
		            ulong local14 = 0

		            System.Boolean boolean3 = UnityEngine.Object.op_Equality(transform, local14) //(Object x, Object y)

		            if (boolean3 == False)
		                local10 += 1
		            endif
                    

		            UnityEngine.GameObject gameObject = base.gameObject

		            System.String name = gameObject.name
		        else
		            ulong local20 = 0
		            return local20
		        endif
                

		        UnityEngine.GameObject gameObject2 = base.gameObject

		        System.String name2 = gameObject2.name
		    else

		        UnityEngine.GameObject gameObject3 = base.gameObject

		        System.String name3 = gameObject3.name
		    endif
            

		    System.String string = System.String.Concat("Animator is missing in HybridRagdollComponent for gameobject: ", name3) //(String str0, String str1)

		    UnityEngine.GameObject gameObject4 = base.gameObject

		    UnityEngine.Debug.LogError(string, gameObject4) //(Object message, Object context)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridRagdollComponent
	ProjectM.ContentTesting.TestGroupFlags ProjectM.ContentTesting.IGameObjectContentTest.get_TestGroups()
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridRagdollComponent
	System.Void ProjectM.ContentTesting.IGameObjectContentTest.Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridRagdollComponent
	static System.Boolean IsParentFor(UnityEngine.Transform parent, UnityEngine.Transform transform)

		UnityEngine.Transform[] componentsInChildren = parent.GetComponentsInChildren<UnityEngine.Transform>()

		System.Boolean boolean = System.Linq.Enumerable.Contains<UnityEngine.Transform>(componentsInChildren, transform) //(IEnumerable`1 source, TSource value)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridRagdollComponent
	System.Void .ctor()

		base..ctor()
		return


