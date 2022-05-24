Type: <>c__DisplayClass44_2


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_2
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_2
	System.Void <Update>b__4()
		ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals2 = this.CS$<>8__locals2
		ProjectM.UI.PlayContinueMenuView <>4__this = cS$<>8__locals2.<>4__this
		NewSaveListEntryComponent saveListEntry = this.saveListEntry
		System.Collections.Generic.List`1<ProjectM.SaveFileData> _Saves = <>4__this._Saves
		System.Int32 entryIndex = saveListEntry.EntryIndex
		ulong local7 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals22 = this.CS$<>8__locals2
		T[] _items = _Saves._items
		T t = _items[entryIndex]
		ProjectM.UI.PlayContinueMenuView <>4__this2 = cS$<>8__locals22.<>4__this
		System.Int32 index = this.index

		if (index != <>4__this2._SelectedSaveIndex)
		    <>4__this2._SelectedSaveIndex = index
		    ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals23 = this.CS$<>8__locals2
		    ProjectM.UI.PlayContinueMenuView <>4__this3 = cS$<>8__locals23.<>4__this
		    ulong local15 = 0
		    <>4__this3._CastleHeartDamageMode = local15
		    ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals24 = this.CS$<>8__locals2
		    ProjectM.UI.PlayContinueMenuView <>4__this4 = cS$<>8__locals24.<>4__this
		    ulong local18 = 0
		    <>4__this4._BloodBoundEnabled = local18
		    ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals25 = this.CS$<>8__locals2
		    ProjectM.UI.PlayContinueMenuView <>4__this5 = cS$<>8__locals25.<>4__this
		      = .

		    ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = .ToStruct()

		    ..ctor()
		    ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals26 = this.CS$<>8__locals2
		    ProjectM.UI.PlayContinueMenuView <>4__this6 = cS$<>8__locals26.<>4__this
		endif
        
		return
		throw new System.NullReferenceException()


