Type: SelectShapeshiftTab


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectShapeshiftTab
	System.Void InitializeUI()
		System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry> basicVBloodPowerEntries = this.BasicVBloodPowerEntries
		ulong local2 = 0
		System.Int64 local3 = 32

		if (local2 < )
		    ProjectM.UI.SelectShapeshiftTab/<>c__DisplayClass16_0 enumeratorInstance = new ProjectM.UI.SelectShapeshiftTab/<>c__DisplayClass16_0()

		    enumeratorInstance..ctor()
		    enumeratorInstance.<>4__this = this
		    System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry> basicVBloodPowerEntries2 = this.BasicVBloodPowerEntries
		    ulong local7 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = basicVBloodPowerEntries2._items
		     local9 = _items[local3]
		    enumeratorInstance.entry = local9
		    ProjectM.UI.VBloodShapeshiftEntry entry = enumeratorInstance.entry
		    System.Action action = new System.Action()

		    action..ctor(enumeratorInstance, {'<InitializeUI>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    entry.OnLeftClicked = action
		    ProjectM.UI.VBloodShapeshiftEntry entry2 = enumeratorInstance.entry
		    System.Action`1<UnityEngine.EventSystems.PointerEventData> action2 = new System.Action`1<UnityEngine.EventSystems.PointerEventData>()

		    action2..ctor(enumeratorInstance, {'<InitializeUI>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    entry2.OnBeginDragAction = action2
		    System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry> basicVBloodPowerEntries3 = this.BasicVBloodPowerEntries
		    local2 += 1
		    local3 += 8

		    if (basicVBloodPowerEntries3 == 0)
		    endwhile
            
		    goto INSN_181693175
            
		else
		    System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry> otherVBloodPowerEntries = this.OtherVBloodPowerEntries

		    if (local2 < )
		        ProjectM.UI.SelectShapeshiftTab/<>c__DisplayClass16_1 enumeratorInstance2 = new ProjectM.UI.SelectShapeshiftTab/<>c__DisplayClass16_1()

		        enumeratorInstance2..ctor()
		        enumeratorInstance2.<>4__this = this
		        System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry> otherVBloodPowerEntries2 = this.OtherVBloodPowerEntries
		        ulong local20 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = otherVBloodPowerEntries2._items
		         local22 = _items2[local3]
		        enumeratorInstance2.entry = local22
		        ProjectM.UI.VBloodShapeshiftEntry entry3 = enumeratorInstance2.entry
		        System.Action action3 = new System.Action()

		        action3..ctor(enumeratorInstance2, {'<InitializeUI>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        entry3.OnLeftClicked = action3
		        ProjectM.UI.VBloodShapeshiftEntry entry4 = enumeratorInstance2.entry
		        System.Action`1<UnityEngine.EventSystems.PointerEventData> action4 = new System.Action`1<UnityEngine.EventSystems.PointerEventData>()

		        action4..ctor(enumeratorInstance2, {'<InitializeUI>b__3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        entry4.OnBeginDragAction = action4
		        System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry> otherVBloodPowerEntries3 = this.OtherVBloodPowerEntries
		        local2 += 1
		        local3 += 8

		        if (otherVBloodPowerEntries3 == 0)
		        endwhile
                
		        goto INSN_1816932A3
                
		    else
		        System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry> selectedVBloodPowerEntries = this.SelectedVBloodPowerEntries

		        while (local2 < )
		            ProjectM.UI.SelectShapeshiftTab/<>c__DisplayClass16_2 enumeratorInstance3 = new ProjectM.UI.SelectShapeshiftTab/<>c__DisplayClass16_2()

		            enumeratorInstance3..ctor()
		            System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry> selectedVBloodPowerEntries2 = this.SelectedVBloodPowerEntries
		            ulong local33 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items3 = selectedVBloodPowerEntries2._items
		             local35 = _items3[local3]
		            enumeratorInstance3.entry = local35
		            ProjectM.UI.VBloodShapeshiftEntry entry5 = enumeratorInstance3.entry
		            System.Action`1<UnityEngine.EventSystems.PointerEventData> action5 = new System.Action`1<UnityEngine.EventSystems.PointerEventData>()

		            action5..ctor(enumeratorInstance3, {'<InitializeUI>b__4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		            entry5.OnBeginDragAction = action5
		            System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry> selectedVBloodPowerEntries3 = this.SelectedVBloodPowerEntries
		            local2 += 1
		            local3 += 8
		        endwhile
                
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectShapeshiftTab
	System.Void .ctor()

		base..ctor()
		return


