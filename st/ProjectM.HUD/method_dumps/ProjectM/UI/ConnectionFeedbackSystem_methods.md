Type: ConnectionFeedbackSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ConnectionFeedbackSystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ClientNetworkStateAccessor = constant9

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		ulong local8 = 0
		this._ClientReplayPlayerEnabledAccessor = constant12
		this._LostConnectionString = local8
		this._LostConnectionString.Values = local8
		this._LostConnectionString._LocalizationGUID = local8
		this._LostConnectionString._LocalizationGUID._c = local8
		this._LostConnectionString.<IsModified>k__BackingField = local8

		Unity.Entities.World world = base.World

		ProjectM.ClientBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ClientBootstrapSystem>()
		this._ClientBootstrapSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.UI.UIDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ConnectionFeedbackSystem
	System.Void OnUpdate()
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.UIDataSystem/UIComponents uIComponents = _UIDataSystem.UI

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		    ulong local7 = 0
		    ulong local8 = 0
		    ulong local9 = 0

		    System.Boolean boolean2 = .HasSingleton()

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasSingleton()

		        if (boolean3 == False)
		            ProjectM.ClientBootstrapSystem _ClientBootstrapSystem = this._ClientBootstrapSystem

		            if (_ClientBootstrapSystem._HasBeenConnected != local7)

		                T singleton = .GetSingleton()

		                if ( > local9)
		                    ulong local14 = 0

		                    System.Single unscaledTime = UnityEngine.Time.unscaledTime
		                    System.Single local16 = unscaledTime / 2.5
		                endif
                        
		                ProjectM.ClientBootstrapSystem _ClientBootstrapSystem2 = this._ClientBootstrapSystem

		                Stunlock.Network.ClientConnectState connectionStatus = _ClientBootstrapSystem2.ConnectionStatus
		                System.Boolean local20 = connectionStatus == 5
		            endif
                    
		            ProjectM.UI.SlowConnectionIcon _Icon = this._Icon
		            ulong local23 = 0

		            System.Boolean boolean4 = UnityEngine.Object.op_Equality(_Icon, local23) //(Object x, Object y)

		            if (boolean4 != False)
                        goto INSN_181103752
                    endif
		            ProjectM.UI.SimplePopup _Popup = this._Popup
		            ulong local27 = 0

		            System.Boolean boolean5 = UnityEngine.Object.op_Equality(_Popup, local27) //(Object x, Object y)

		            if (boolean5 == False)
                        goto INSN_18110381F
                    endif

		            INSN_181103752:
		            ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		            ProjectM.UI.UIDataSystem/UIComponents uIComponents2 = _UIDataSystem2.UI
		              = uIComponents2.
		              = uIComponents2.

		            ProjectM.UI.SlowConnectionIcon slowConnectionIcon = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.SlowConnectionIcon>()
		            this._Icon = slowConnectionIcon
		              = uIComponents2.
		              = uIComponents2.

		            ProjectM.UI.SimplePopup simplePopup = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.SimplePopup>()
		            this._Popup = simplePopup
		            ProjectM.UI.SimplePopup _Popup2 = this._Popup
		            System.Action action = new System.Action()
		            ulong local35 = 0
		            ulong local36 = 0

		            action..ctor(local36, {'OnButtonClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		            _Popup2.ButtonClickAction = action
		            ProjectM.UI.SimplePopup _Popup3 = this._Popup

		            _Popup3.BackgroundAlpha = 0.75

		            INSN_18110381F:
		            ProjectM.UI.SlowConnectionIcon _Icon2 = this._Icon
		            ulong local41 = 0

		            System.Boolean boolean6 = UnityEngine.Object.op_Inequality(_Icon2, local41) //(Object x, Object y)

		            if (boolean6 == False)
                        goto INSN_18110388D
                    endif
		            ProjectM.UI.SlowConnectionIcon _Icon3 = this._Icon

		            UnityEngine.GameObject gameObject = _Icon3.gameObject

		            StunShared.UI.UIHelper.SetActive(gameObject, local8) //(GameObject gameObject, Boolean isActive)
		            ProjectM.UI.SlowConnectionIcon _Icon4 = this._Icon

		            _Icon4.alpha = local9

		            INSN_18110388D:
		            ProjectM.UI.SimplePopup _Popup4 = this._Popup
		            ulong local51 = 0

		            System.Boolean boolean7 = UnityEngine.Object.op_Inequality(_Popup4, local51) //(Object x, Object y)

		            if (boolean7 == False)
                        goto INSN_181103B9A
                    endif
		            ProjectM.UI.UIDataSystem _UIDataSystem3 = this._UIDataSystem
		            ProjectM.UI.UIDataSystem/UIComponents uIComponents3 = _UIDataSystem3.UI

		            if (local7 == 0)
                        goto INSN_181103B44
                    endif
		            ProjectM.ClientBootstrapSystem _ClientBootstrapSystem3 = this._ClientBootstrapSystem
		            Stunlock.Network.ConnectionStatusChangeReason disconnectChangeReason = _ClientBootstrapSystem3.DisconnectChangeReason

		            if (disconnectChangeReason == constant78)
                        goto INSN_181103AA4
                    endif
		            ulong local57 = 0
		            ulong local58 = 0
		              = uIComponents3.
		              = local35.
		            UnityEngine.GameObject CachedGameObject = _Popup4.<CachedGameObject>k__BackingField

		            if (local58 >= CachedGameObject)
                        goto INSN_181103983
                    endif
		            System.Int32 0 = 0

		            if ( != disconnectChangeReason)
		                local57 += 1
		            endwhile
                    
		            goto INSN_181103BDC
                    
		            System.Int32 0 = 0

		            INSN_181103983:

		            System.Boolean isEmpty = _Popup4.IsEmpty
		              = uIComponents3.

		            if (isEmpty != False)
                        goto INSN_1811039E6
                    endif
		            StunLocalization.LocalizedKeyValue[] local62 = new StunLocalization.LocalizedKeyValue[1]

		            StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		            INSN_1811039E6:
		            StunLocalization.LocalizedKeyValue[] local65 = new StunLocalization.LocalizedKeyValue[0]

		            System.String string = local65.ToString()
		            local68 = local65

		            StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		            ulong local70 = 0
		            local65[0] = constant101
		            local65[0] = local71
		            local65[0] = local72
		            local65[0] = local73

		            System.Boolean boolean8 = .Set(local70, local65) //(LocalizationKey key, LocalizedKeyValue[] values)

		            INSN_181103AA4:
		              = uIComponents3.
		            StunLocalization.LocalizedKeyValue[] local76 = new StunLocalization.LocalizedKeyValue[1]
		            ProjectM.ClientBootstrapSystem _ClientBootstrapSystem4 = this._ClientBootstrapSystem

		            StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		            ulong local81 = 0
		            local76[0] = constant111
		            local76[0] = local82
		            local76[0] = local83
		            local76[0] = local84

		            System.Boolean boolean9 = .Set(local81, local76) //(LocalizationKey key, LocalizedKeyValue[] values)

		            INSN_181103B44:
		            ProjectM.UI.SimplePopup _Popup5 = this._Popup
		              = uIComponents3.

		            _Popup5.Show()
		        endif
                
		        return

		        INSN_181103BDC:
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ConnectionFeedbackSystem
	static System.Void OnButtonClick()
		System.Int32 2 = 2

		ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ConnectionFeedbackSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ConnectionFeedbackSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


