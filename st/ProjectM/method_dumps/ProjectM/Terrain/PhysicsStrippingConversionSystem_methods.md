Type: PhysicsStrippingConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PhysicsStrippingConversionSystem
	System.Void OnUpdate()
		ProjectM.Terrain.PhysicsStrippingConversionSystem/<>c__DisplayClass0_0 enumeratorInstance = new ProjectM.Terrain.PhysicsStrippingConversionSystem/<>c__DisplayClass0_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		ulong local5 = 0

		ProjectM.ApplicationConversionTarget applicationConversionTarget = ProjectM.ConversionSettingsSystem.ApplicationConversionTarget
		System.Boolean local7 = applicationConversionTarget == 2
		enumeratorInstance.serverStripping = local7

		Unity.Entities.World world = base.World

		ProjectM.GameObjectLookupConversionSystem existingSystem = world.GetExistingSystem<ProjectM.GameObjectLookupConversionSystem>()
		UnityEngine.GameObject terrain = existingSystem.Terrain
		ulong local13 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(terrain, local13) //(Object x, Object y)

		if (boolean == False)

		    if (enumeratorInstance.serverStripping != boolean)
		    endif
            
		    System.Boolean serverStripping = enumeratorInstance.serverStripping

		    System.String string = System.String.Format("PhysicsStripping: IsChunk? {0}, AsDedicatedServer? {1}", boolean, boolean) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.Log(string) //(Object message)
		    ulong local19 = 0

		    System.Boolean isBatchMode = UnityEngine.Application.isBatchMode

		    if (isBatchMode == False)
                goto INSN_184A48B89
            endif

		    Unity.Entities.EntityQueryBuilder entities = .Entities
		    System.Int32 112 = 112
		      = entities.
		      = entities.
		      = entities.
		      = entities.

		    ..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    .ForEach<Unity.Physics.Authoring.PhysicsBodyAuthoring>()

		    Unity.Entities.EntityQueryBuilder entities2 = .Entities
		      = entities2.
		      = entities2.
		      = entities2.
		    System.Int32 112 = 112
		      = entities2.

		    ..ctor(enumeratorInstance, {'<OnUpdate>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    .ForEach<Unity.Physics.Authoring.PhysicsShapeAuthoring>()

		    Unity.Entities.EntityQueryBuilder entities3 = .Entities
		    System.Int32 112 = 112
		      = entities3.
		      = entities3.
		      = entities3.
		      = entities3.

		    ..ctor(enumeratorInstance, {'<OnUpdate>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    .ForEach<Unity.Physics.Authoring.PhysicsBodyAuthoring>()
		endif
        
		return

		INSN_184A48B89:

		UnityEngine.Debug.LogWarning("Blocking PhysicsConversionStripping in main editor process (or in build?). We don't support destroying things during conversion there!") //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PhysicsStrippingConversionSystem
	System.Void DeleteAllStackedStaticParentBodies(System.Boolean serverStripping, UnityEngine.GameObject gameObject)

		Unity.Physics.Authoring.PhysicsBodyAuthoring componentInParent = ProjectM.GetComponentUtility.GetComponentInParent<Unity.Physics.Authoring.PhysicsBodyAuthoring>(gameObject) //(GameObject gameObject)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(componentInParent, local5) //(Object x, Object y)

		if (boolean == False)

		    if (componentInParent.m_MotionType == 2)

		        UnityEngine.Transform transform = componentInParent.transform

		        UnityEngine.Transform parent = transform.parent
		        ulong local12 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(parent, local12) //(Object x, Object y)

		        if (boolean2 == False)

		            ProjectM.Physics.PhysicsChildAuthoring component = componentInParent.GetComponent<ProjectM.Physics.PhysicsChildAuthoring>()
		            ulong local16 = 0

		            System.Boolean boolean3 = UnityEngine.Object.op_Inequality(component, local16) //(Object x, Object y)

		            if (boolean3 == False)

		                if (serverStripping == False)

		                    ProjectM.Presentation.CanFadeOutComponent component2 = componentInParent.GetComponent<ProjectM.Presentation.CanFadeOutComponent>()
		                    ulong local20 = 0

		                    System.Boolean boolean4 = UnityEngine.Object.op_Inequality(component2, local20) //(Object x, Object y)

		                    if (boolean4 != False)
                                goto INSN_184A48680
                            endif
		                endif
                        

		                UnityEngine.Transform transform2 = componentInParent.transform

		                UnityEngine.Transform parent2 = transform2.parent

		                UnityEngine.GameObject gameObject = parent2.gameObject
		                ulong local28 = 0

		                Unity.Physics.Authoring.PhysicsBodyAuthoring componentInParent2 = ProjectM.GetComponentUtility.GetComponentInParent<Unity.Physics.Authoring.PhysicsBodyAuthoring>(gameObject) //(GameObject gameObject)
		                ulong local31 = 0

		                System.Boolean boolean5 = UnityEngine.Object.op_Inequality(componentInParent2, local31) //(Object x, Object y)

		                if (boolean5 == False)
                            goto INSN_184A485CB
                        endif

		                if (componentInParent2.m_MotionType == 2)
                            goto INSN_184A48614
                        endif

		                INSN_184A485CB:

		                Unity.Entities.StaticOptimizeEntity componentInParent3 = ProjectM.GetComponentUtility.GetComponentInParent<Unity.Entities.StaticOptimizeEntity>(gameObject) //(GameObject gameObject)
		                ulong local35 = 0

		                System.Boolean boolean6 = UnityEngine.Object.op_Inequality(componentInParent3, local35) //(Object x, Object y)

		                if (boolean6 == False)
                            goto INSN_184A48621
                        endif

		                INSN_184A48614:

		                UnityEngine.GameObject gameObject2 = componentInParent3.gameObject

		                INSN_184A48621:
		                ulong local40 = 0

		                System.Boolean boolean7 = UnityEngine.Object.op_Equality(gameObject2, local40) //(Object x, Object y)

		                if (boolean7 != False)
                            goto INSN_184A48680
                        endif

		                UnityEngine.Object.DestroyImmediate(componentInParent, True) //(Object obj, Boolean allowDestroyingAssets)
		            endwhile
                    
		            goto INSN_184A4840D
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PhysicsStrippingConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PhysicsStrippingConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


