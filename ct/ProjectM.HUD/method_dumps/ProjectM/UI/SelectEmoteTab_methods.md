Type: SelectEmoteTab


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectEmoteTab
	System.Void InitializeUI()
		System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry> basicVBloodEmoteEntries = this.BasicVBloodEmoteEntries
		ulong local2 = 0
		System.Int64 local3 = 32

		if (local2 < )
		    ProjectM.UI.SelectEmoteTab/<>c__DisplayClass15_0 enumeratorInstance = new ProjectM.UI.SelectEmoteTab/<>c__DisplayClass15_0()

		    enumeratorInstance..ctor()
		    enumeratorInstance.<>4__this = this
		    System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry> basicVBloodEmoteEntries2 = this.BasicVBloodEmoteEntries
		    ulong local7 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = basicVBloodEmoteEntries2._items
		     local9 = _items[local3]
		    enumeratorInstance.entry = local9
		    ProjectM.UI.VBloodEmoteEntry entry = enumeratorInstance.entry
		    System.Action action = new System.Action()

		    action..ctor(enumeratorInstance, {'<InitializeUI>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    entry.OnLeftClicked = action
		    ProjectM.UI.VBloodEmoteEntry entry2 = enumeratorInstance.entry
		    System.Action`1<UnityEngine.EventSystems.PointerEventData> action2 = new System.Action`1<UnityEngine.EventSystems.PointerEventData>()

		    action2..ctor(enumeratorInstance, {'<InitializeUI>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    entry2.OnBeginDragAction = action2
		    System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry> basicVBloodEmoteEntries3 = this.BasicVBloodEmoteEntries
		    local2 += 1
		    local3 += 8

		    if (basicVBloodEmoteEntries3 == 0)
		    endwhile
            
		    goto INSN_1830B0A53
            
		else
		    System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry> selectedVBloodEmoteEntries = this.SelectedVBloodEmoteEntries

		    while (local2 < )
		        ProjectM.UI.SelectEmoteTab/<>c__DisplayClass15_1 enumeratorInstance2 = new ProjectM.UI.SelectEmoteTab/<>c__DisplayClass15_1()

		        enumeratorInstance2..ctor()
		        System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry> selectedVBloodEmoteEntries2 = this.SelectedVBloodEmoteEntries
		        ulong local20 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = selectedVBloodEmoteEntries2._items
		         local22 = _items2[local3]
		        enumeratorInstance2.entry = local22
		        ProjectM.UI.VBloodEmoteEntry entry3 = enumeratorInstance2.entry
		        System.Action`1<UnityEngine.EventSystems.PointerEventData> action3 = new System.Action`1<UnityEngine.EventSystems.PointerEventData>()

		        action3..ctor(enumeratorInstance2, {'<InitializeUI>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        entry3.OnBeginDragAction = action3
		        System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry> selectedVBloodEmoteEntries3 = this.SelectedVBloodEmoteEntries
		        local2 += 1
		        local3 += 8
		    endwhile
            
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectEmoteTab
	System.Void .ctor()

		base..ctor()
		return


