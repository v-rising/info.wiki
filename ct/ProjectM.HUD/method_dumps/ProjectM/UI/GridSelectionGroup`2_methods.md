Type: GridSelectionGroup`2


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Boolean get_CanSelectEntries()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Void set_CanSelectEntries(System.Boolean value)
		this. = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Int32 get_SelectedEntryIndex()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Void set_SelectedEntryIndex(System.Int32 value)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Int32 get_HoveredEntryIndex()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Void set_HoveredEntryIndex(System.Int32 value)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Boolean get_AnyEntrySelected()

		System.Int32 selectedEntryIndex = this.get_SelectedEntryIndex()
		return selectedEntryIndex
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Collections.Generic.List`1<E> get_Entries()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Boolean TryGetSelectedEntry(T& entry)
		  = this.

		System.Int32 selectedEntryIndex = this.get_SelectedEntryIndex()

		T entry = this.GetEntry(selectedEntryIndex) //(Int32 )
		entry. = entry

		System.Boolean boolean = UnityEngine.Object.op_Inequality()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Boolean TryGetHoveredEntry(T& entry)
		  = this.

		System.Int32 hoveredEntryIndex = this.get_HoveredEntryIndex()

		T entry = this.GetEntry(hoveredEntryIndex) //(Int32 )
		entry. = entry

		System.Boolean boolean = UnityEngine.Object.op_Inequality()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Boolean TryGetEntry(System.Int32 index, T& entry)
		  = this.

		T entry = .GetEntry(index) //(Int32 )
		entry. = entry

		System.Boolean boolean = UnityEngine.Object.op_Inequality()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Void TrySelectEntry(System.Int32 index)
		  = this.

		T local2 = .GetEntry(index) //(Int32 )
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean local5 = UnityEngine.Object.op_Inequality()

		if (local5 != False)
		      = .

		    this.set_SelectedEntryIndex(local4) //(Int32 )



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Void OnEntryInitialized(T entry, E data)
		ProjectM.UI.GridSelectionGroup`2/<>c__DisplayClass33_0<T,E> enumeratorInstance = new ProjectM.UI.GridSelectionGroup`2/<>c__DisplayClass33_0<T,E>()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.entry = entry
		T entry = enumeratorInstance.entry
		System.Action action = new System.Action()

		action..ctor()
		action. = action
		T entry2 = enumeratorInstance.entry
		System.Action action2 = new System.Action()

		action2..ctor()
		action2. = action2
		T entry3 = enumeratorInstance.entry
		System.Action action3 = new System.Action()

		action3..ctor()
		action3. = action3
		T entry4 = enumeratorInstance.entry
		System.Action`1<UnityEngine.EventSystems.PointerEventData> action4 = new System.Action`1<UnityEngine.EventSystems.PointerEventData>()

		action4..ctor()
		action4. = action4
		T entry5 = enumeratorInstance.entry
		System.Action`1<UnityEngine.EventSystems.PointerEventData> action5 = new System.Action`1<UnityEngine.EventSystems.PointerEventData>()

		action5..ctor()
		action5. = action5
		T entry6 = enumeratorInstance.entry
		  = .

		if (entry5 == 0)
		      = .
		    System.Action action6 = new System.Action()

		    action6..ctor()
		     += 8
		    . = action6
		endif
        
		T entry7 = enumeratorInstance.entry
		System.Action action7 = new System.Action()

		action7..ctor()
		action7. = action7
		  = this.

		if (action7 == 0)
            goto INSN_1848178AC
        endif
		T entry8 = enumeratorInstance.entry

		action7.Invoke(entry8) //(T )

		INSN_1848178AC:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Void .ctor(T prefab, UnityEngine.UI.LayoutGroup parent, System.Action`2<T,E> onEntryUpdate, System.Boolean canSelectEntries, System.Action`1<T> onEntryInitialized, System.Collections.Generic.List`1<T> preInstantiatedEntries)
		. = 18446744073709551614
		ulong local7 = 0
		ulong local8 = 0
		  = local7.

		if ( == 1)
		endif
        
		UnityEngine.RectTransform local9 = new UnityEngine.RectTransform()
		  = .
		local9. = local9
		ulong local10 = 0

		base..ctor()
		  = local9.



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Void ResetState()

		this.set_SelectedEntryIndex(-1) //(Int32 )

		this.set_HoveredEntryIndex(-1) //(Int32 )
		ulong local2 = 0
		ulong local3 = 0

		base.SetFocused(local3, local2) //(Boolean focus, Direction direction)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Void OnFocused(ProjectM.UI.Focusable/Direction direction)
		System.Int32 local2 = direction.value__

		if ( == 1)

		    if (local2 != 0)

		        if (local2 == 0)
                    goto INSN_18481ABF7
                endif

		        if (local2 != 0)

		            if (local2 == 0)
                        goto INSN_18481AC0F
                    endif

		            if (local2 != 1)
                        goto INSN_18481ABE0
                    endif
		        endif
                
		        ulong local3 = 0

		        this.set_HoveredEntryIndex(local3) //(Int32 )
		    endif
            
		    this. = 1
		    return

		    INSN_18481ABF7:
		      = this.

		    if (GridLayoutGroup != 0)
                goto INSN_18481AC56
            endif

		    INSN_18481AC0F:
		      = this.

		    INSN_18481AC56:
		      = this.
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Void Refresh(System.Collections.Generic.List`1<E> entries, System.Boolean selectOnMouseDown)
		this. = entries
		  = this.

		this.RefreshEntries(entries) //(List`1 )

		if ( == 0)
		    System.Int64 local3 = 0xFFFFFFFF

		    this.set_HoveredEntryIndex(local3) //(Int32 )
		      = this.
		    ulong local4 = 0

		    StunShared.UI.UI_Cache`1<T> entryCache = this.get_EntryCache()

		    System.Collections.Generic.List`1<T> elements = entryCache.get_Elements()

		    System.Int32 count = elements.get_Count()

		    if (local4 < count)
		          = this.

		        StunShared.UI.UI_Cache`1<T> entryCache2 = elements.get_EntryCache()

		        System.Collections.Generic.List`1<T> elements2 = entryCache2.get_Elements()

		        T item = elements2.get_Item(local4) //(Int32 )
		        item. = selectOnMouseDown

		        if ( == 0)
		              = this.
		            local4 += 1
		        endif
                

		        this.set_HoveredEntryIndex(local4) //(Int32 )
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Void HandleInput(ProjectM.InputState inputState)
		ulong local3 = 0
		ulong local4 = 0

		if (constant5 != 1)
		    ulong local5 = 0
		      = this.

		    StunShared.UI.UI_Cache`1<T> local6 = .get_EntryCache()

		    System.Collections.Generic.List`1<T> local7 = local6.get_Elements()

		    System.Collections.Generic.List`1/Enumerator<T> local8 = .GetEnumerator()

		    [instruction error - managed method being called is null]

		    if (constant21 != 0)

		        if ( != 0)
		            System.Int64 local10 = 1
		        else
		            ulong local13 = 0
		        endif
                
		          = local4.

		        if (local13 >= constant23)
                    goto INSN_184810F46
                endif
		        local13 += local13
		        local13 += 1

		        INSN_184810F46:
		        ulong local15 = 0
		          = local13.

		        if (local12 != 0)
                    goto INSN_184811477
                endif
		         += constant36
		        local13 += 312
		        local13 += constant28
		        ulong local16 = 0
		        ulong local17 = 0

		        .SetFocused(local5, local17) //(Boolean focus, Direction direction)
		    else

		        if ( != local3)

		            if ( == local3)
		                ulong local18 = 0
		                System.Int64 local19 = 0x80000000

		                System.Boolean local20 = inputState.IsInputDown()

		                if (local20 != False)

		                    System.Boolean local21 = this.get_CanSelectEntries()

		                    if (local21 != False)

		                        System.Int32 local22 = this.get_HoveredEntryIndex()

		                        this.TrySelectEntry(local22) //(Int32 )
		                    endif
                            
		                    ulong local23 = 0
		                    System.Int64 local24 = 0x8000000000

		                    System.Boolean local25 = inputState.IsInputDown()

		                    if (local25 == False)
                                goto INSN_184811057
                            endif
		                    System.Int64 local26 = 0xFFFFFFFF

		                    this.set_SelectedEntryIndex(local26) //(Int32 )

		                    INSN_184811057:

		                    System.Boolean local27 = this.get_AnyEntrySelected()

		                    if (local27 != False)
                                goto INSN_1848112B5
                            endif

		                    System.Int32 local28 = this.get_HoveredEntryIndex()
		                    ulong local29 = 0
		                    System.Int64 local30 = 0x20000000000

		                    System.Boolean local31 = inputState.IsInputDown()

		                    if (local31 == False)
                                goto INSN_1848110FB
                            endif
		                    local28 += 1
		                      = this.

		                    if (local31 != False)
                                goto INSN_18481137E
                            endif

		                    if (local28 >= local28)
                                goto INSN_1848110FB
                            endif
		                    System.Boolean local32 = this.<CanSelectEntries>k__BackingField

		                    if (local32 == False)
                                goto INSN_1848110FB
                            endif
		                    ulong local33 = 0
		                    System.Int32 2 = 2
		                    System.Int64 local34 = 1

		                    local32.SetFocused(local34, 2) //(Boolean focus, Direction direction)
		                    ulong local35 = 0
		                    ulong local36 = 0
		                    ulong local37 = 0

		                    base.SetFocused(local37, local36) //(Boolean focus, Direction direction)

		                    INSN_1848110FB:
		                    ulong local38 = 0
		                    System.Int64 local39 = 0x10000000000

		                    System.Boolean local40 = inputState.IsInputDown()

		                    if (local40 == False)
                                goto INSN_1848111CA
                            endif
		                      = this.
		                      = local40.
		                      = this.

		                    if (local28 <= local28)
                                goto INSN_1848111CA
                            endif
		                    StunShared.UI.EntryGroup`2<T,E> local41 = this._EntryGroup

		                    if (local41 == 0)
                                goto INSN_1848111CA
                            endif
		                    ulong local42 = 0
		                    System.Int64 local43 = 1

		                    local41.SetFocused()
		                    ulong local44 = 0
		                    ulong local45 = 0
		                    ulong local46 = 0

		                    base.SetFocused(local46, local45) //(Boolean focus, Direction direction)

		                    INSN_1848111CA:
		                    ulong local47 = 0
		                    System.Int64 local48 = 0x80000000000

		                    System.Boolean local49 = inputState.IsInputDown()

		                    if (local49 == False)
                                goto INSN_184811219
                            endif
		                      = this.

		                    if (local49 != False)
                                goto INSN_1848113F7
                            endif

		                    System.Int32 local50 = this.get_HoveredEntryIndex()
		                    System.Int32 local51 = local50 + 1

		                    INSN_184811219:
		                    ulong local52 = 0
		                    System.Int64 local53 = 0x40000000000

		                    System.Boolean local54 = inputState.IsInputDown()

		                    if (local54 == False)
                                goto INSN_184811268
                            endif
		                      = this.

		                    if (local54 != False)
                                goto INSN_184811435
                            endif

		                    System.Int32 local55 = this.get_HoveredEntryIndex()
		                    System.Int32 local56 = local55 - 1

		                    INSN_184811268:
		                      = this.

		                    System.Int32 local57 = this.get_Count()

		                    this.set_HoveredEntryIndex(local56) //(Int32 )
		                endif
                        

		                if ( == 0)
		                    System.Int64 local58 = 0xFFFFFFFF

		                    this.set_HoveredEntryIndex(local58) //(Int32 )
		                    System.Int64 local59 = 0xFFFFFFFF

		                    this.set_SelectedEntryIndex(local59) //(Int32 )
		                endif
                        
		                this. = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GridSelectionGroup`2
	System.Void DeselectEntry()

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()


