Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PhysicsDebugSystem/<>c
	static System.Void .cctor()
		ProjectM.Physics.PhysicsDebugSystem/<>c enumeratorInstance = new ProjectM.Physics.PhysicsDebugSystem/<>c()

		enumeratorInstance..ctor()
		ProjectM.Physics.PhysicsDebugSystem/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PhysicsDebugSystem/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PhysicsDebugSystem/<>c
	System.Void <OnUpdate>b__2_0(ProjectM.Tiles.TileModelComponent prefabComponent, ProjectM.Network.NetworkedComponent networkedComponent)

		ProjectM.Physics.IgnorePhysicsDebugSystem component = prefabComponent.GetComponent<ProjectM.Physics.IgnorePhysicsDebugSystem>()
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local5) //(Object x, Object y)

		if (boolean == False)
		    ulong local8 = 0

		    UnityEngine.Transform transform = prefabComponent.transform
		    ulong local12 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(transform, local12) //(Object x, Object y)

		    if (boolean2 != False)

		        UnityEngine.GameObject gameObject = transform.gameObject

		        Unity.Physics.Authoring.PhysicsShapeAuthoring component2 = gameObject.GetComponent<Unity.Physics.Authoring.PhysicsShapeAuthoring>()
		        ulong local18 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(component2, local18) //(Object x, Object y)

		        UnityEngine.GameObject gameObject2 = transform.gameObject

		        Unity.Physics.Authoring.PhysicsBodyAuthoring component3 = gameObject2.GetComponent<Unity.Physics.Authoring.PhysicsBodyAuthoring>()
		        ulong local24 = 0

		        System.Boolean boolean4 = UnityEngine.Object.op_Inequality(component3, local24) //(Object x, Object y)

		        UnityEngine.Transform parent = transform.parent
		    endif
            
		    ulong local28 = 0

		    Unity.Physics.Authoring.PhysicsBodyAuthoring[] componentsInChildren = prefabComponent.GetComponentsInChildren<Unity.Physics.Authoring.PhysicsBodyAuthoring>()
		    ulong local31 = 0
		    ulong local32 = 0
		    System.Int32 length = componentsInChildren.Length

		    if (local31 >= length)
                goto INSN_18202CC50
            endif
		    Unity.Physics.Authoring.PhysicsBodyAuthoring physicsBodyAuthoring = componentsInChildren[local32]

		    UnityEngine.GameObject gameObject3 = physicsBodyAuthoring.gameObject

		    UnityEngine.GameObject gameObject4 = prefabComponent.gameObject

		    System.Boolean boolean5 = UnityEngine.Object.op_Equality(gameObject3, gameObject4) //(Object x, Object y)

		    if (boolean5 != False)
                goto INSN_18202CC47
            endif

		    UnityEngine.GameObject gameObject5 = physicsBodyAuthoring.gameObject

		    ProjectM.Physics.IgnorePhysicsDebugSystem component4 = gameObject5.GetComponent<ProjectM.Physics.IgnorePhysicsDebugSystem>()
		    ulong local45 = 0

		    System.Boolean boolean6 = UnityEngine.Object.op_Inequality(component4, local45) //(Object x, Object y)

		    if (boolean6 != False)
                goto INSN_18202CC47
            endif

		    UnityEngine.GameObject gameObject6 = physicsBodyAuthoring.gameObject

		    ProjectM.Physics.PhysicsChildAuthoring component5 = gameObject6.GetComponent<ProjectM.Physics.PhysicsChildAuthoring>()
		    ulong local51 = 0

		    System.Boolean boolean7 = UnityEngine.Object.op_Inequality(component5, local51) //(Object x, Object y)

		    if (boolean7 != False)
                goto INSN_18202CC47
            endif

		    System.Boolean enabled = physicsBodyAuthoring.enabled

		    System.Boolean enabled2 = physicsBodyAuthoring.enabled

		    if (enabled2 != False)
                goto INSN_18202CC50
            endif

		    INSN_18202CC47:
		    local32 += 1

		    INSN_18202CC50:

		    Unity.Physics.Authoring.PhysicsShapeAuthoring[] componentsInChildren2 = prefabComponent.GetComponentsInChildren<Unity.Physics.Authoring.PhysicsShapeAuthoring>()
		    ulong local58 = 0
		    ulong local59 = 0
		    System.Int32 length2 = componentsInChildren2.Length

		    if (local58 >= length2)
                goto INSN_18202CD03
            endif
		    Unity.Physics.Authoring.PhysicsShapeAuthoring physicsShapeAuthoring = componentsInChildren2[local59]

		    UnityEngine.GameObject gameObject7 = physicsShapeAuthoring.gameObject

		    UnityEngine.GameObject gameObject8 = prefabComponent.gameObject

		    System.Boolean boolean8 = UnityEngine.Object.op_Equality(gameObject7, gameObject8) //(Object x, Object y)

		    if (boolean8 != False)
                goto INSN_18202CCFA
            endif

		    System.Boolean enabled3 = physicsShapeAuthoring.enabled

		    System.Boolean enabled4 = physicsShapeAuthoring.enabled

		    if (enabled4 != False)
                goto INSN_18202CD03
            endif

		    INSN_18202CCFA:
		    local59 += 1

		    INSN_18202CD03:
		    enabled4 = enabled3

		    if (enabled4 == False)
                goto INSN_18202D04E
            endif

		    if (enabled3 == False)
                goto INSN_18202CF3C
            endif

		    if (local8 != 0)
                goto INSN_18202CF3C
            endif
		    System.String[] local72 = new System.String[6]
		    local72[0] = "Networked TileModel "

		    UnityEngine.GameObject gameObject9 = prefabComponent.gameObject

		    System.String name = gameObject9.name
		    local72[1] = name

		    UnityEngine.Transform transform2 = prefabComponent.transform

		    UnityEngine.Transform parent2 = transform2.parent
		    ulong local82 = 0

		    System.Boolean boolean9 = UnityEngine.Object.op_Equality(parent2, local82) //(Object x, Object y)

		    if (boolean9 == False)
                goto INSN_18202CE0C
            endif

		    INSN_18202CE0C:

		    UnityEngine.Transform transform3 = prefabComponent.transform

		    UnityEngine.Transform parent3 = transform3.parent

		    if (parent3 == 0)
                goto INSN_18202CE3F
            endif

		    UnityEngine.GameObject gameObject10 = parent3.gameObject

		    INSN_18202CE3F:

		    System.String string = System.String.Format(" in parent {0}", gameObject10) //(String format, Object arg0)
		    throw new System.IndexOutOfRangeException()
		    local72[3] = " does not have a PhysicsBody even though one or more children has PhysicsShape. Make sure to add a PhysicsBody to "

		    UnityEngine.GameObject gameObject11 = prefabComponent.gameObject

		    System.String name2 = gameObject11.name
		    local72[4] = name2
		    local72[5] = "."

		    System.String string2 = System.String.Concat(local72) //(String[] values)

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    INSN_18202CF3C:

		    if (enabled == False)
                goto INSN_18202D04E
            endif

		    UnityEngine.GameObject gameObject12 = prefabComponent.gameObject

		    System.String name3 = gameObject12.name

		    UnityEngine.Transform transform4 = prefabComponent.transform

		    UnityEngine.Transform parent4 = transform4.parent
		    ulong local109 = 0

		    System.Boolean boolean10 = UnityEngine.Object.op_Equality(parent4, local109) //(Object x, Object y)

		    if (boolean10 == False)
                goto INSN_18202CFC4
            endif

		    INSN_18202CFC4:

		    UnityEngine.Transform transform5 = prefabComponent.transform

		    UnityEngine.Transform parent5 = transform5.parent

		    if (parent5 == 0)
                goto INSN_18202CFF7
            endif

		    UnityEngine.GameObject gameObject13 = parent5.gameObject

		    INSN_18202CFF7:

		    System.String string3 = System.String.Format(" in parent {0}", gameObject13) //(String format, Object arg0)

		    System.String string4 = System.String.Concat("Networked TileModel ", name3, string3, " has children with active PhysicsBody. Make sure to disable PhysicsBody on children.") //(String str0, String str1, String str2, String str3)

		    UnityEngine.Debug.LogError(string4) //(Object message)
		endif
        
		return
		throw new System.NullReferenceException()


