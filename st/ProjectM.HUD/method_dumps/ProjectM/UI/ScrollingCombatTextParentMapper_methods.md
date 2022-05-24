Type: ScrollingCombatTextParentMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentMapper
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentMapper
	System.Void OnDestroy()
		StunShared.UI.EntryGroup`2<SCTText,ProjectM.UI.ScrollingCombatTextParentMapper/EntryData> _Elements = this._Elements

		if (_Elements != 0)

		    _Elements.Destroy()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentMapper
	System.Void OnUpdate()
		ProjectM.UI.ScrollingCombatTextParentMapper/<>c__DisplayClass5_0 enumeratorInstance = new ProjectM.UI.ScrollingCombatTextParentMapper/<>c__DisplayClass5_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		enumeratorInstance.gameDataSystem = _GameDataSystem

		if (this._Elements == 0)

		    Unity.Entities.EntityQueryBuilder entities = .Entities
		    System.Int32 112 = 112
		      = entities.
		      = entities.
		      = entities.
		      = entities.

		    ..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    .ForEach<ProjectM.UI.UICanvasBase>()

		    if (this._Elements == 0)
                goto INSN_18168B186
            endif
		endif
        

		Unity.Entities.World world = base.World

		ProjectM.UI.ScrollingCombatTextParentBinderSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.UI.ScrollingCombatTextParentBinderSystem>()
		StunShared.UI.EntryGroup`2<SCTText,ProjectM.UI.ScrollingCombatTextParentMapper/EntryData> _Elements = this._Elements

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()

		_Elements.RefreshEntries()

		INSN_18168B186:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentMapper
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


