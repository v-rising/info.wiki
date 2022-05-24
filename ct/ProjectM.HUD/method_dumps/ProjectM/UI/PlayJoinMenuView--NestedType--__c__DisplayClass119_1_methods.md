Type: <>c__DisplayClass119_1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_1
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_1
	System.Void <Update>b__0(NewServerListEntryComponent entry)
		ProjectM.UI.ServerListEntryUIData data = entry.Data
		ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_0 cS$<>8__locals1 = this.CS$<>8__locals1
		  = entry.
		  = entry.
		ProjectM.UI.PlayJoinMenuView <>4__this = cS$<>8__locals1.<>4__this

		System.Boolean boolean = System.String.op_Inequality()

		if (boolean != False)
		    ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_0 cS$<>8__locals12 = this.CS$<>8__locals1
		    ProjectM.UI.PlayJoinMenuView <>4__this2 = cS$<>8__locals12.<>4__this
		    <>4__this2._SelectedSession = data
		    ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_0 cS$<>8__locals13 = this.CS$<>8__locals1
		    ProjectM.UI.PlayJoinMenuView <>4__this3 = cS$<>8__locals13.<>4__this
		    ulong local12 = 0
		    <>4__this3._CastleHeartDamageMode = local12
		    ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_0 cS$<>8__locals14 = this.CS$<>8__locals1
		    ProjectM.UI.PlayJoinMenuView <>4__this4 = cS$<>8__locals14.<>4__this
		    <>4__this4._BloodBoundEnabled = local12
		    ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_0 cS$<>8__locals15 = this.CS$<>8__locals1
		    ProjectM.UI.PlayJoinMenuView <>4__this5 = cS$<>8__locals15.<>4__this
		    ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_0 cS$<>8__locals16 = this.CS$<>8__locals1
		    ProjectM.UI.PlayJoinMenuView <>4__this6 = cS$<>8__locals16.<>4__this
		    <>4__this6._Password = ""
		    ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_0 cS$<>8__locals17 = this.CS$<>8__locals1
		    ProjectM.UI.PlayJoinMenuView <>4__this7 = cS$<>8__locals17.<>4__this

		    <>4__this7.GetServerRules()
		    ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_0 cS$<>8__locals18 = this.CS$<>8__locals1
		    ProjectM.UI.ServerListSystem serverListSystem = cS$<>8__locals18.serverListSystem
		      = this.
		      = this.

		    serverListSystem.PingServer()
		endif
        

		if ( == 0)
            goto INSN_18281F02F
        endif
		ProjectM.UI.PlayJoinMenuView/<>c__DisplayClass119_0 cS$<>8__locals19 = this.CS$<>8__locals1
		ProjectM.UI.PlayJoinMenuView <>4__this8 = cS$<>8__locals19.<>4__this
		<>4__this8._SetPasswordFocus = True

		INSN_18281F02F:
		return
		throw new System.NullReferenceException()


