Type: <>c__DisplayClass44_1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_1
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_1
	System.Void <Update>b__1(NewServerListEntryComponent entry)
		  = entry.
		  = entry.

		if ( != 0)
		      = entry.

		    System.Boolean boolean = Stunlock.Network.IPUtility.TryParseStringToIp()

		    if (boolean != False)
		        ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals1 = this.CS$<>8__locals1
		        ProjectM.UI.ServerListSystem serverListSystem = cS$<>8__locals1.serverListSystem

		        serverListSystem.PingServer()
		    endif
            
		    ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals12 = this.CS$<>8__locals1
		    ProjectM.UI.PlayContinueMenuView <>4__this = cS$<>8__locals12.<>4__this

		    System.Boolean boolean2 = System.String.op_Inequality()

		    if (boolean2 == False)
                goto INSN_182828056
            endif
		    ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals13 = this.CS$<>8__locals1
		    ProjectM.UI.PlayContinueMenuView <>4__this2 = cS$<>8__locals13.<>4__this
		    <>4__this2._SelectedSaveIndex = 4294967295
		    ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals14 = this.CS$<>8__locals1
		    ProjectM.UI.PlayContinueMenuView <>4__this3 = cS$<>8__locals14.<>4__this
		    <>4__this3._SelectedSession = 0
		    ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals15 = this.CS$<>8__locals1
		    ProjectM.UI.PlayContinueMenuView <>4__this4 = cS$<>8__locals15.<>4__this
		    ulong local19 = 0
		    <>4__this4._CastleHeartDamageMode = local19
		    ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals16 = this.CS$<>8__locals1
		    ProjectM.UI.PlayContinueMenuView <>4__this5 = cS$<>8__locals16.<>4__this
		    <>4__this5._BloodBoundEnabled = local19
		    ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals17 = this.CS$<>8__locals1
		    ProjectM.UI.PlayContinueMenuView <>4__this6 = cS$<>8__locals17.<>4__this
		    ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals18 = this.CS$<>8__locals1
		    ProjectM.UI.PlayContinueMenuView <>4__this7 = cS$<>8__locals18.<>4__this
		    <>4__this7._Password = ""
		    ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals19 = this.CS$<>8__locals1
		    ProjectM.UI.PlayContinueMenuView <>4__this8 = cS$<>8__locals19.<>4__this
		    System.Text.StringBuilder _DescriptionSB = <>4__this8._DescriptionSB

		    System.Text.StringBuilder stringBuilder = _DescriptionSB.Clear()

		    System.Boolean boolean3 = Stunlock.Network.IPUtility.TryParseStringToIp()

		    if (boolean3 == False)
                goto INSN_182828056
            endif
		    ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals110 = this.CS$<>8__locals1
		    ProjectM.UI.PlayContinueMenuView <>4__this9 = cS$<>8__locals110.<>4__this

		    <>4__this9.GetServerRules()

		    INSN_182828056:

		    if ( == 0)
                goto INSN_182828078
            endif
		    ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0 cS$<>8__locals111 = this.CS$<>8__locals1
		    ProjectM.UI.PlayContinueMenuView <>4__this10 = cS$<>8__locals111.<>4__this
		    <>4__this10._SetPasswordFocus = True

		    INSN_182828078:
		    return
		    throw new System.NullReferenceException()


