Type: AnimatorParameterSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimatorParameterSystem
	Unity.Collections.NativeList`1<ProjectM.Sequencer.AnimatorParameterSystem/Entry> get_Entries()
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimatorParameterSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._Entries = local1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimatorParameterSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimatorParameterSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0

		Unity.Collections.NativeSortExtension.Sort<ProjectM.Sequencer.AnimatorParameterSystem/Entry>()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    T current = .Current
		      = .
		      = .
		      = .
		      = .
		      = .

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.Hybrid.HybridModelUser>()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.Hybrid.HybridModelUser componentData = .GetComponentData<ProjectM.Hybrid.HybridModelUser>()

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.Hybrid.HybridModelAnimationComponent>()

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            ProjectM.Hybrid.HybridModelAnimationComponent componentObject = .GetComponentObject<ProjectM.Hybrid.HybridModelAnimationComponent>()
		            UnityEngine.Animator animator = componentObject.Animator

		            System.String string = .ToString()

		            if (constant44 == 0)
                        goto INSN_18493104A
                    endif

		            if (constant44 == 0)
                        goto INSN_184931029
                    endif

		            if (constant44 == 0)
                        goto INSN_184931007
                    endif

		            if (constant44 == 1)

		                animator.SetTrigger(string) //(String name)

		                INSN_184931007:

		                animator.SetBoolString()

		                INSN_184931029:

		                animator.SetIntegerString()

		                INSN_18493104A:

		                animator.SetFloatString()
		            endif
                    

		            .Dispose()

		            if (local35 != 0)
                        goto INSN_1849310E0
                    endif

		            local4.Clear()
		            return
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_1849310E0:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimatorParameterSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimatorParameterSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


