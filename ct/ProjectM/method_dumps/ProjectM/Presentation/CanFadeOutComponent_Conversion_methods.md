Type: CanFadeOutComponent_Conversion


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CanFadeOutComponent_Conversion
	System.Void OnUpdate()
		ProjectM.Presentation.CanFadeOutComponent_Conversion/<>c__DisplayClass0_0 enumeratorInstance = new ProjectM.Presentation.CanFadeOutComponent_Conversion/<>c__DisplayClass0_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		System.Collections.Generic.List`1<Unity.Entities.Entity> list = new System.Collections.Generic.List`1<Unity.Entities.Entity>()

		list..ctor()
		enumeratorInstance.faders = list

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Presentation.CanFadeOutComponent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CanFadeOutComponent_Conversion
	static System.Void FillAndSetupFadersRecursively(GameObjectConversionSystem converisonSystem, UnityEngine.GameObject gameObject, System.Collections.Generic.List`1<Unity.Entities.Entity> faders)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		ProjectM.Presentation.NoFadeOutComponent component = gameObject.GetComponent<ProjectM.Presentation.NoFadeOutComponent>()
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local7) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.MeshRenderer component2 = gameObject.GetComponent<UnityEngine.MeshRenderer>()
		    ulong local11 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(component2, local11) //(Object x, Object y)

		    if (boolean2 != False)

		        Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		          = entities.
		          = entities.

		        System.Collections.Generic.IEnumerator`1<T> iEnumerator = .System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		        if (iEnumerator == 0)
                    goto INSN_181DFE6C7
                endif

		        if (local4 < local19)
		            local4 += local4

		            if (local4 == local19)
                        goto INSN_181DFE6AD
                    endif
		            local4 += 1
		        endif
                
		          = iEnumerator.

		        Unity.Entities.EntityManager dstEntityManager = converisonSystem.DstEntityManager

		        System.Boolean boolean3 = .HasComponent<Unity.Rendering.RenderMesh>()

		        if (boolean3 != False)
		        endwhile
                
		        goto INSN_181DFE7A6
                

		        faders.Add()

		        Unity.Entities.EntityManager dstEntityManager2 = converisonSystem.DstEntityManager

		        System.Boolean boolean4 = .AddComponentData<ProjectM.Presentation.ShaderProperty_DitherAlpha>()

		        Unity.Entities.EntityManager dstEntityManager3 = converisonSystem.DstEntityManager

		        System.Boolean boolean5 = .AddComponentData<ProjectM.Presentation.AnimateDitherAlpha>()

		        INSN_181DFE6AD:
		        iEnumerator += iEnumerator
		        boolean5 += constant37

		        INSN_181DFE6C7:

		        if (iEnumerator == 0)
                    goto INSN_181DFE70E
                endif

		        INSN_181DFE70E:

		        if (local33 != 0)
                    goto INSN_181DFE7AC
                endif
		    endif
            

		    UnityEngine.Transform transform = gameObject.transform

		    System.Int32 childCount = transform.childCount

		    if (local4 >= childCount)
                goto INSN_181DFE785
            endif

		    UnityEngine.Transform transform2 = gameObject.transform

		    UnityEngine.Transform child = transform2.GetChild(local4) //(Int32 index)

		    UnityEngine.GameObject gameObject = child.gameObject

		    ProjectM.Presentation.CanFadeOutComponent_Conversion.FillAndSetupFadersRecursively(converisonSystem, gameObject, faders) //(GameObjectConversionSystem converisonSystem, GameObject gameObject, List`1 faders)
		    local4 += 1
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_181DFE7A6:
		throw new System.NullReferenceException()

		INSN_181DFE7AC:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CanFadeOutComponent_Conversion
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CanFadeOutComponent_Conversion
	System.Void OnCreateForCompiler()

		base..ctor()
		return


