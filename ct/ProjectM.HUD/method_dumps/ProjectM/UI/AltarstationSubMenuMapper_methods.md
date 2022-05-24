Type: AltarstationSubMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationSubMenuMapper
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local4[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local4[1] = componentType2

		[instruction error - managed method being called is null]
		this._LocalPlayerQuery = constant26
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'AltarstationSubMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local14[0] = componentType3

		[instruction error - managed method being called is null]

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationSubMenuMapper
	System.Void OnUpdate()
		ProjectM.UI.AltarstationSubMenuMapper/<>c__DisplayClass8_0 enumeratorInstance = new ProjectM.UI.AltarstationSubMenuMapper/<>c__DisplayClass8_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.GameDataSystem>()
		enumeratorInstance.gameDataSystem = orCreateSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.UI.BuildMenuMapper existingSystem = world3.GetExistingSystem<ProjectM.UI.BuildMenuMapper>()
		ulong local16 = 0
		ulong local17 = 0
		enumeratorInstance.altarstationNullData = local16

		[instruction error - managed method being called is null]
		enumeratorInstance.target = local16

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.AltarstationSubMenu>()

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean != False)

		    if ( != 0)
		        Unity.Entities.Entity target = enumeratorInstance.target
		        ulong local35 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean != False)

		            Unity.Entities.EntityManager entityManager = base.EntityManager
		            Unity.Entities.EntityQuery _LocalPlayerQuery = this._LocalPlayerQuery

		            Unity.Entities.Entity localPlayer = ProjectM.UI.GameplayHelper.GetLocalPlayer(_LocalPlayerQuery) //(EntityQuery localPlayerQuery)

		            ProjectM.Altarstation value = .Value
		            ProjectM.PrefabGUID local44 = value.AbilityGuid

		            System.Boolean boolean2 = ProjectM.UI.GameplayHelper.HasBuff()
		            System.Int64 local46 = 1
		              = local46.

		            UnityEngine.GameObject gameObject = local46.gameObject

		            StunShared.UI.UIHelper.SetActive(gameObject, local46) //(GameObject gameObject, Boolean isActive)
		              = gameObject.

		            UnityEngine.GameObject gameObject2 = gameObject.gameObject

		            StunShared.UI.UIHelper.SetActive(gameObject2, local46) //(GameObject gameObject, Boolean isActive)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationSubMenuMapper
	System.Boolean RequirementsFulfilled(Unity.Entities.DynamicBuffer`1<ProjectM.AltarRequirementBuffer> requirements, System.Single resourceMultiplier, Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    ProjectM.AltarRequirementBuffer current = .Current
		    ProjectM.PrefabGUID local12 = current.ItemGuid

		    System.Boolean boolean2 = ProjectM.InventoryUtilities.HasItemInInventory()

		    if (boolean2 == False)
		        ulong local14 = 0
		        local5 += 1
		    else
		        local5 += 1
		    endif
            

		    .Dispose()

		    if (constant24 != 0)
                goto INSN_18255D5C1
            endif

		    if (local5 == 0)
                goto INSN_18255D59C
            endif
		    System.Int32 -1 = 4294967295

		    if ( == 79)
                goto INSN_18255D59E
            endif

		    INSN_18255D59C:

		    INSN_18255D59E:
		    return True

		    INSN_18255D5C1:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationSubMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data> list = new System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data>()

		list..ctor()
		this._BonusDatas = list
		System.Collections.Generic.List`1<AltarstationAbilityEntry/Data> list2 = new System.Collections.Generic.List`1<AltarstationAbilityEntry/Data>()

		list2..ctor()
		this._AbilityDatas = list2
		System.Collections.Generic.List`1<ProjectM.UI.RequirementEntry/Data> list3 = new System.Collections.Generic.List`1<ProjectM.UI.RequirementEntry/Data>()

		list3..ctor()
		this._RequirementDatas = list3
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list4 = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list4..ctor()
		this._InputDatas = list4

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AltarstationSubMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


