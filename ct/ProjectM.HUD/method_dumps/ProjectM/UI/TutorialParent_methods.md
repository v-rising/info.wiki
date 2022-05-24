Type: TutorialParent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialParent
	System.Void Initialized()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<ProjectM.UI.TutorialObjective> list = new System.Collections.Generic.List`1<ProjectM.UI.TutorialObjective>()

		list..ctor()
		this._TutorialObjectives = list

		ProjectM.UI.TutorialObjective[] componentsInChildren = base.GetComponentsInChildren<ProjectM.UI.TutorialObjective>(True) //(Boolean includeInactive)
		System.Int32 length = componentsInChildren.Length

		if (local2 < length)
		    ProjectM.UI.TutorialObjective tutorialObjective = componentsInChildren[local2]

		    length.Add(tutorialObjective) //(T item)
		    local2 += 1
		endif
        

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_1827C5C15
        endif

		UnityEngine.GameObject gameObject = local1.gameObject
		ulong local13 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local13) //(GameObject gameObject, Boolean isActive)

		INSN_1827C5C15:

		.Dispose()

		if (local14 != 0)
            goto INSN_1827C5C70
        endif
		return
		throw new System.NullReferenceException()

		INSN_1827C5C70:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialParent
	System.Void AddComponent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		.AddComponentObject(entity, this) //(Entity entity, Object componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialParent
	System.Boolean ShouldAutoComplete()
		System.Single _ActiveQuestTime = this._ActiveQuestTime
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialParent
	System.Void Update()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		if (this._CurrentQuest > local1)
		    ulong local4 = 0

		    System.Single deltaTime = UnityEngine.Time.deltaTime
		    this._ActiveQuestTime = deltaTime
		    StunShared.UI.TutorialObjectiveType _CurrentQuest = this._CurrentQuest
		    ulong local7 = 0

		    ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		    System.Int32 local10 = _CurrentQuest.value__
		    System.Single _ActiveQuestTime = this._ActiveQuestTime
		    System.Single _ActivationDelayTime = this._ActivationDelayTime

		    if (_ActivationDelayTime <= _ActiveQuestTime)

		        if (local10 == _CurrentQuest)

		            if (_ActivationDelayTime <= _ActiveQuestTime)
		                System.Single _CompleteDelayTime = this._CompleteDelayTime
		                ulong local14 = 0

		                System.Single deltaTime2 = UnityEngine.Time.deltaTime
		                this._CompleteDelayTime = _CompleteDelayTime
		                ulong local16 = 0
		                StunShared.UI.Motion2DInOut motions = this.Motions
		                ulong local19 = 0

		                StunShared.UI.Evaluateable/State state = motions.Evaluate(local19) //(Boolean show)

		                if (state == 2)
		                    this._CurrentQuest = local2
		                endif
                        

		                while (this._CurrentQuest == local2)
		                    StunShared.UI.Motion2DInOut motions2 = this.Motions
		                    ulong local23 = 0

		                    StunShared.UI.Evaluateable/State state2 = motions2.Evaluate(local23) //(Boolean show)
		                    System.Collections.Generic.List`1<ProjectM.UI.TutorialObjective> _QueuedTutorialQuests = this._QueuedTutorialQuests
		                    System.Int32 _size = _QueuedTutorialQuests._size

		                    if (_size <= 0)
                                goto INSN_1827C611A
                            endif

		                    if (_size == 0)
		                        ulong local27 = 0

		                        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                    endif
                            
		                    T[] _items = _QueuedTutorialQuests._items
		                    T local29 = _items[0]

		                    [instruction error - managed method being called is null]
		                    this._CurrentQuest = constant21
		                    this._ActiveQuestTime = local2
		                    this._CompleteDelayTime = 1
		                      = .
		                    this._AutoCompleteTime = 
		                      = .
		                    this._MinimumActiveTime = 

		                    if (this._NextQuestHaveNoActivation == local2)
                                goto INSN_1827C5EB6
                            endif
		                else
		                    StunShared.UI.Motion2DInOut motions3 = this.Motions

		                    StunShared.UI.Evaluateable/State state3 = motions3.Evaluate(True) //(Boolean show)
		                endwhile
                        
		                goto INSN_1827C611A
                        
		                  = _CurrentQuest.
		            endif
                    
		            this._ActivationDelayTime = _ActivationDelayTime
		            this._NextQuestHaveNoActivation = local2
		            System.Collections.Generic.List`1<ProjectM.UI.TutorialObjective> _TutorialObjectives = this._TutorialObjectives

		            System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		            System.Boolean boolean = .MoveNext()

		            if (boolean == False)
                        goto INSN_1827C5F39
                    endif

		            UnityEngine.GameObject gameObject = local1.gameObject
		            ulong local41 = 0

		            StunShared.UI.UIHelper.SetActive(gameObject, local41) //(GameObject gameObject, Boolean isActive)

		            INSN_1827C5F39:
		            local2 += 1

		            .Dispose()

		            if (constant34 != 0)
                        goto INSN_1827C615E
                    endif

		            if (local2 == 0)
                        goto INSN_1827C5F9F
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_1827C5F9F:

		            System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		            System.Boolean boolean2 = .MoveNext()

		            if (boolean2 == False)
                        goto INSN_1827C60AB
                    endif

		            System.String string = local1.ToString()
		              = string.

		            System.Boolean boolean3 = string.HasFlag()

		            if (boolean3 == False)
                        goto INSN_1827C5FD0
                    endif

		            UnityEngine.GameObject gameObject2 = local1.gameObject

		            StunShared.UI.UIHelper.SetActive(gameObject2, True) //(GameObject gameObject, Boolean isActive)

		            INSN_1827C60AB:

		            .Dispose()

		            if (string != 0)
                        goto INSN_1827C617E
                    endif
		            ulong local54 = 0

		            .RemoveAt(local54) //(Int32 index)

		            INSN_1827C611A:
		            return
		            throw new System.NullReferenceException()

		            INSN_1827C615E:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_1827C617E:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialParent
	System.Void ClearAllActiveQuests()
		System.Collections.Generic.List`1<ProjectM.UI.TutorialObjective> _QueuedTutorialQuests = this._QueuedTutorialQuests
		this._CurrentQuest = 0

		_QueuedTutorialQuests.Clear()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialParent
	System.Void AddTutorialQuest(StunShared.UI.TutorialObjectiveType tutorialQuestType, System.Boolean instaActivate)
		. = 18446744073709551614
		System.Int32 local3 = tutorialQuestType.value__
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<ProjectM.UI.TutorialObjective> _TutorialObjectives = this._TutorialObjectives

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.String string = local4.ToString()

		    if (string == local3)
		        System.Collections.Generic.List`1<ProjectM.UI.TutorialObjective> _QueuedTutorialQuests = this._QueuedTutorialQuests

		        System.Boolean boolean2 = _QueuedTutorialQuests.Contains(local4) //(T item)

		        if (boolean2 == False)
		            System.Collections.Generic.List`1<ProjectM.UI.TutorialObjective> _QueuedTutorialQuests2 = this._QueuedTutorialQuests

		            _QueuedTutorialQuests2.Add(local4) //(T item)
		            this._NextQuestHaveNoActivation = instaActivate
		        else
		        endif
                

		        .Dispose()

		        if (constant24 != 0)
                    goto INSN_1827C5878
                endif
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1827C5878:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialParent
	System.Boolean HasTutorialQuest(StunShared.UI.TutorialObjectiveType tutorialQuestType)
		System.Int32 local3 = tutorialQuestType.value__
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<ProjectM.UI.TutorialObjective> _QueuedTutorialQuests = this._QueuedTutorialQuests

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.String string = local4.ToString()

		    if (string == local3)
		        local6 += 1
		    else
		        local6 += 1
		    endif
            

		    .Dispose()

		    if (constant18 != 0)
                goto INSN_1827C5A71
            endif

		    if (local6 == 0)
                goto INSN_1827C5A52
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 60)
                goto INSN_1827C5A52
            endif
		    return local5

		    INSN_1827C5A52:
		    ulong local15 = 0
		    return local15
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1827C5A71:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialParent
	StunShared.UI.TutorialObjectiveType GetCurrentQuest()
		StunShared.UI.TutorialObjectiveType _CurrentQuest = this._CurrentQuest
		return _CurrentQuest



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TutorialParent
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.TutorialObjective> list = new System.Collections.Generic.List`1<ProjectM.UI.TutorialObjective>()

		list..ctor()
		this._QueuedTutorialQuests = list

		base..ctor()
		return


