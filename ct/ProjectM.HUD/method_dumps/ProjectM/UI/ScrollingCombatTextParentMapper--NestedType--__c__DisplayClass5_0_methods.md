Type: <>c__DisplayClass5_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentMapper/<>c__DisplayClass5_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentMapper/<>c__DisplayClass5_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity entity, ProjectM.UI.UICanvasBase canvas)
		ProjectM.UI.ScrollingCombatTextParentMapper <>4__this = this.<>4__this
		StunShared.UI.EntryGroup`2<SCTText,ProjectM.UI.ScrollingCombatTextParentMapper/EntryData> entryGroup = new StunShared.UI.EntryGroup`2<SCTText,ProjectM.UI.ScrollingCombatTextParentMapper/EntryData>()

		entryGroup..ctor()
		<>4__this._Elements = entryGroup
		ProjectM.UI.ScrollingCombatTextParentMapper <>4__this2 = this.<>4__this
		StunShared.UI.EntryGroup`2<SCTText,ProjectM.UI.ScrollingCombatTextParentMapper/EntryData> _Elements = <>4__this2._Elements
		System.Action`2<SCTText,ProjectM.UI.ScrollingCombatTextParentMapper/EntryData> <>9__5_1 = ProjectM.UI.ScrollingCombatTextParentMapper/<>c.<>9__5_1

		if (<>9__5_1 == 0)
		    ProjectM.UI.ScrollingCombatTextParentMapper/<>c <>c = ProjectM.UI.ScrollingCombatTextParentMapper/<>c.<>9
		    System.Action`2<SCTText,ProjectM.UI.ScrollingCombatTextParentMapper/EntryData> action = new System.Action`2<SCTText,ProjectM.UI.ScrollingCombatTextParentMapper/EntryData>()

		    action..ctor(<>c, {'<OnUpdate>b__5_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.ScrollingCombatTextParentMapper/<>c.<>9 = action
		endif
        
		ProjectM.UI.ScrollingCombatTextParentMapper <>4__this3 = this.<>4__this
		System.Action`2<SCTText,ProjectM.UI.ScrollingCombatTextParentMapper/EntryData> <>9__2 = this.<>9__2
		StunShared.UI.EntryGroup`2<SCTText,ProjectM.UI.ScrollingCombatTextParentMapper/EntryData> _Elements2 = <>4__this3._Elements

		if (<>9__2 != 0)
            goto INSN_181B465B7
        endif
		System.Action`2<SCTText,ProjectM.UI.ScrollingCombatTextParentMapper/EntryData> action2 = new System.Action`2<SCTText,ProjectM.UI.ScrollingCombatTextParentMapper/EntryData>()

		action2..ctor(this, {'<OnUpdate>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		this.<>9__2 = action2

		INSN_181B465B7:
		this.<>9__2 = action2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentMapper/<>c__DisplayClass5_0
	System.Void <OnUpdate>b__2(SCTText element, ProjectM.UI.ScrollingCombatTextParentMapper/EntryData data)
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		ulong local4 = 0

		ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem.ManagedDataRegistry

		if (gameDataSystem == 0)

		    System.Boolean boolean = .TryGet<ProjectM.UI.ManagedSCTTypeData>()

		    if (boolean == False)
                goto INSN_181B46818
            endif

		    if (element != 0)
                goto INSN_181B46760
            endif
		      = local4.

		    element.RefreshData()
		    return

		    INSN_181B46818:

		    UnityEngine.Debug.LogError("Did not find SCT Type, something is horribly wrong! :(") //(Object message)
		    throw new System.NullReferenceException()


