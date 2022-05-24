Type: LoginSession


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void add_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)

		System.Delegate delegate = System.Delegate.Combine()

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1819717B3
            endif
		endif
        

		if (delegate == this)
		    return

		    INSN_1819717B3:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void remove_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)

		System.Delegate delegate = System.Delegate.Remove()

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_181971853
            endif
		endif
        

		if (delegate == this)
		    return

		    INSN_181971853:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void .ctor(VivoxUnity.Client client, VivoxUnity.AccountId accountId)
		VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> readWriteDictionary = new VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession>()

		readWriteDictionary..ctor()
		this._channelSessions = readWriteDictionary
		System.Collections.Generic.List`1<VivoxUnity.ChannelId> list = new System.Collections.Generic.List`1<VivoxUnity.ChannelId>()

		list..ctor()
		this._channelsToDelete = list
		VivoxUnity.Common.ReadWriteHashSet`1<VivoxUnity.AccountId> readWriteHashSet = new VivoxUnity.Common.ReadWriteHashSet`1<VivoxUnity.AccountId>()

		readWriteHashSet..ctor()
		this._blockedSubscriptions = readWriteHashSet
		VivoxUnity.Common.ReadWriteHashSet`1<VivoxUnity.AccountId> readWriteHashSet2 = new VivoxUnity.Common.ReadWriteHashSet`1<VivoxUnity.AccountId>()

		readWriteHashSet2..ctor()
		this._allowedSubscriptions = readWriteHashSet2
		VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.IPresenceSubscription,VivoxUnity.Private.PresenceSubscription> readWriteDictionary2 = new VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.IPresenceSubscription,VivoxUnity.Private.PresenceSubscription>()

		readWriteDictionary2..ctor()
		this._presenceSubscriptions = readWriteDictionary2
		VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IDirectedTextMessage> readWriteQueue = new VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IDirectedTextMessage>()

		readWriteQueue..ctor()
		this._directedMessages = readWriteQueue
		VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IFailedDirectedTextMessage> readWriteQueue2 = new VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IFailedDirectedTextMessage>()

		readWriteQueue2..ctor()
		this._failedDirectedMessages = readWriteQueue2
		VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IAccountArchiveMessage> readWriteQueue3 = new VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IAccountArchiveMessage>()

		readWriteQueue3..ctor()
		this._accountArchive = readWriteQueue3
		VivoxUnity.Private.DirectedMessageResult directedMessageResult = new VivoxUnity.Private.DirectedMessageResult()

		directedMessageResult..ctor()
		directedMessageResult.<RequestId>k__BackingField = ""
		this._directedMessageResult = directedMessageResult
		VivoxUnity.Private.ArchiveQueryResult archiveQueryResult = new VivoxUnity.Private.ArchiveQueryResult()

		archiveQueryResult..ctor()
		this._accountArchiveResult = archiveQueryResult
		VivoxUnity.Common.ReadWriteHashSet`1<VivoxUnity.AccountId> readWriteHashSet3 = new VivoxUnity.Common.ReadWriteHashSet`1<VivoxUnity.AccountId>()

		readWriteHashSet3..ctor()
		this._crossMutedCommunications = readWriteHashSet3
		VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.AccountId> readWriteQueue4 = new VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.AccountId>()

		readWriteQueue4..ctor()
		this._incomingSubscriptionRequests = readWriteQueue4
		this._participantPropertyFrequency = 100

		base..ctor()

		if (accountId != 0)
		    System.String _name = accountId._name

		    [instruction error - managed method being called is null]

		    if (readWriteQueue4 != 0)
		        System.String _domain = accountId._domain

		        [instruction error - managed method being called is null]

		        if (readWriteQueue4 != 0)
		            System.String _issuer = accountId._issuer

		            [instruction error - managed method being called is null]

		            if (readWriteQueue4 != 0)
                        goto INSN_181971681
                    endif
		        endif
                

		        if (client == 0)
                    goto INSN_1819716D0
                endif
		        this.<Key>k__BackingField = accountId

		        System.String string = accountId.ToString()
		        this._accountHandle = string
		        System.String _accountHandle = this._accountHandle

		        System.String string2 = System.String.Concat("sg_", _accountHandle) //(String str0, String str1)
		        this._groupHandle = string2
		        this._client = client
		        VivoxUnity.Client _client = this._client
		        VivoxUnity.Private.TextToSpeech textToSpeech = new VivoxUnity.Private.TextToSpeech()
		        System.Collections.Generic.List`1<VivoxUnity.ITTSVoice> list2 = new System.Collections.Generic.List`1<VivoxUnity.ITTSVoice>()

		        list2..ctor()
		        textToSpeech._ttsAvailableVoices = list2

		        textToSpeech..ctor()
		        textToSpeech._client = _client
		        VivoxUnity.Private.TTSMessageQueue tTSMessageQueue = new VivoxUnity.Private.TTSMessageQueue()
		        System.Collections.Generic.List`1<VivoxUnity.TTSMessage> list3 = new System.Collections.Generic.List`1<VivoxUnity.TTSMessage>()

		        list3..ctor()
		        tTSMessageQueue._messages = list3

		        tTSMessageQueue..ctor()
		        tTSMessageQueue._parentTTS = textToSpeech
		        textToSpeech._ttsMessages = tTSMessageQueue
		        ulong local35 = 0

		        VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		        VivoxUnity.VxClient/HandleEventMessage handleEventMessage = new VivoxUnity.VxClient/HandleEventMessage()

		        handleEventMessage..ctor(textToSpeech, {'InstanceOnEventMessageReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        instance.add_EventMessageReceived(handleEventMessage) //(HandleEventMessage value)
		        this._ttsSubSystem = textToSpeech
		        ulong local40 = 0

		        VivoxUnity.VxClient instance2 = VivoxUnity.VxClient.Instance
		        VivoxUnity.VxClient/HandleEventMessage handleEventMessage2 = new VivoxUnity.VxClient/HandleEventMessage()

		        handleEventMessage2..ctor(this, {'Instance_EventMessageReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        instance2.add_EventMessageReceived(handleEventMessage2) //(HandleEventMessage value)
		        return
		    endif
            
		    System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		    argumentNullException..ctor("accountId") //(String paramName)

		    INSN_1819716D0:
		    System.ArgumentNullException argumentNullException2 = new System.ArgumentNullException()

		    argumentNullException2..ctor("client") //(String paramName)



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void Instance_EventMessageReceived(vx_evt_base_t eventMessage)

		vx_event_type type = eventMessage.type

		if (type > 7)

		    if (type == 8)
		        System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		        ulong local14 = 0

		        System.Boolean boolean = System.IntPtr.op_Equality({'constant22' (constant value of type System.IntPtr)}, local14) //(IntPtr value1, IntPtr value2)
		        vx_evt_subscription_t vx_evt_subscription_t = new vx_evt_subscription_t()
		        ulong local18 = 0

		        vx_evt_subscription_t..ctor({'constant22' (constant value of type System.IntPtr)}, local18) //(IntPtr cPtr, Boolean cMemoryOwn)

		        System.String account_handle = vx_evt_subscription_t.account_handle
		        System.String _accountHandle = this._accountHandle

		        System.Boolean boolean2 = System.String.op_Inequality(account_handle, _accountHandle) //(String a, String b)

		        if (boolean2 == False)
		            VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.AccountId> _incomingSubscriptionRequests = this._incomingSubscriptionRequests

		            System.String buddy_uri = vx_evt_subscription_t.buddy_uri

		            System.String displayname = vx_evt_subscription_t.displayname
		            VivoxUnity.AccountId accountId = new VivoxUnity.AccountId()

		            accountId..ctor(buddy_uri, displayname) //(String uri, String displayname)

		            _incomingSubscriptionRequests.Enqueue(accountId) //(T item)
		        endif
                
		        return
		    endif
            

		    if (type != 33)
                goto INSN_181970164
            endif

		    this.HandleMediaComplete(eventMessage) //(vx_evt_base_t eventMessage)

		    INSN_181970164:

		    if (type <= 5)
		        this += constant36

		        this.HandleUserToUserMessage(eventMessage) //(vx_evt_base_t eventMessage)

		        this.HandleAccountArchiveMessage(eventMessage) //(vx_evt_base_t eventMessage)

		        this.HandleAccountArchiveQueryEnd(eventMessage) //(vx_evt_base_t eventMessage)

		        this.HandleAccountSendMessageFailed(eventMessage) //(vx_evt_base_t eventMessage)
		    endif
            

		    if (type != 2)
                goto INSN_1819701DC
            endif

		    this.HandleAccountLoginStateChangeEvt(eventMessage) //(vx_evt_base_t eventMessage)

		    INSN_1819701DC:

		    if (type == 7)

		        this.HandleBuddyPresenceEvt(eventMessage) //(vx_evt_base_t eventMessage)
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void HandleMediaComplete(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local4 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local4) //(IntPtr value1, IntPtr value2)
		vx_evt_media_completion_t vx_evt_media_completion_t = new vx_evt_media_completion_t()

		vx_evt_media_completion_t..ctor()
		vx_evt_media_completion_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_evt_media_completion_t.swigCPtr = swigCPtr

		if (this._isInjectingAudio != False)
		    System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		    this._isInjectingAudio = False

		    if (propertyChanged != 0)
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs..ctor("IsInjectingAudio") //(String propertyName)

		        propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void HandleBuddyPresenceEvt(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local3 = 0
		ulong local5 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant22' (constant value of type System.IntPtr)}, local5) //(IntPtr value1, IntPtr value2)
		vx_evt_buddy_presence_t vx_evt_buddy_presence_t = new vx_evt_buddy_presence_t()

		vx_evt_buddy_presence_t..ctor()
		vx_evt_buddy_presence_t.swigCMemOwn = local3

		[instruction error - managed method being called is null]
		vx_evt_buddy_presence_t.swigCPtr = swigCPtr

		System.Boolean boolean2 = System.String.op_Inequality()

		if (boolean2 == False)

		    System.String buddy_uri = vx_evt_buddy_presence_t.buddy_uri
		    VivoxUnity.AccountId accountId = new VivoxUnity.AccountId()
		    ulong local18 = 0

		    accountId..ctor()
		    VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.IPresenceSubscription,VivoxUnity.Private.PresenceSubscription> _presenceSubscriptions = this._presenceSubscriptions

		    System.Boolean boolean3 = _presenceSubscriptions.ContainsKey(accountId) //(TK key)

		    if (boolean3 != False)
		        VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.IPresenceSubscription,VivoxUnity.Private.PresenceSubscription> _presenceSubscriptions2 = this._presenceSubscriptions

		        VivoxUnity.IPresenceSubscription item = _presenceSubscriptions2.Item

		        System.String buddy_uri2 = vx_evt_buddy_presence_t.buddy_uri
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local25 = 0

		        if (item == 0)
                    goto INSN_18196F7D3
                endif
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( == PresenceSubscription)
		        else
		            ulong local26 = 0
		        endif
                

		        if (item == 0)
                    goto INSN_18196F7CA
                endif

		        item.UpdateLocation()
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_18196F7D3:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void HandleUserToUserMessage(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local12 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant22' (constant value of type System.IntPtr)}, local12) //(IntPtr value1, IntPtr value2)
		vx_evt_user_to_user_message_t vx_evt_user_to_user_message_t = new vx_evt_user_to_user_message_t()
		ulong local16 = 0

		vx_evt_user_to_user_message_t..ctor({'constant22' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)

		System.String account_handle = vx_evt_user_to_user_message_t.account_handle
		System.String _accountHandle = this._accountHandle

		System.Boolean boolean2 = System.String.op_Inequality(account_handle, _accountHandle) //(String a, String b)

		if (boolean2 == False)
		    VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IDirectedTextMessage> _directedMessages = this._directedMessages
		    VivoxUnity.Private.DirectedTextMessage directedTextMessage = new VivoxUnity.Private.DirectedTextMessage()

		    directedTextMessage..ctor()
		    ulong local25 = 0

		    System.DateTime now = System.DateTime.Now
		    directedTextMessage.<ReceivedTime>k__BackingField = now

		    System.String message_body = vx_evt_user_to_user_message_t.message_body
		    directedTextMessage.<Message>k__BackingField = message_body

		    System.String from_uri = vx_evt_user_to_user_message_t.from_uri

		    System.String from_displayname = vx_evt_user_to_user_message_t.from_displayname
		    VivoxUnity.AccountId accountId = new VivoxUnity.AccountId()

		    accountId..ctor(from_uri, from_displayname) //(String uri, String displayname)
		    directedTextMessage.<Sender>k__BackingField = accountId

		    System.String application_stanza_body = vx_evt_user_to_user_message_t.application_stanza_body
		    directedTextMessage.<ApplicationStanzaBody>k__BackingField = application_stanza_body

		    System.String application_stanza_namespace = vx_evt_user_to_user_message_t.application_stanza_namespace
		    directedTextMessage.<ApplicationStanzaNamespace>k__BackingField = application_stanza_namespace

		    System.String language = vx_evt_user_to_user_message_t.language
		    directedTextMessage.<Language>k__BackingField = language
		    directedTextMessage.<LoginSession>k__BackingField = this

		    _directedMessages.Enqueue(directedTextMessage) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void HandleAccountLoginStateChangeEvt(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local4 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local4) //(IntPtr value1, IntPtr value2)
		vx_evt_account_login_state_change_t vx_evt_account_login_state_change_t = new vx_evt_account_login_state_change_t()

		vx_evt_account_login_state_change_t..ctor()
		vx_evt_account_login_state_change_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_evt_account_login_state_change_t.swigCPtr = swigCPtr

		System.Boolean boolean2 = System.String.op_Inequality()

		if (boolean2 == False)

		    this.set_State()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void HandleSubscription(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local12 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant20' (constant value of type System.IntPtr)}, local12) //(IntPtr value1, IntPtr value2)
		vx_evt_subscription_t vx_evt_subscription_t = new vx_evt_subscription_t()
		ulong local16 = 0

		vx_evt_subscription_t..ctor({'constant20' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)

		System.String account_handle = vx_evt_subscription_t.account_handle
		System.String _accountHandle = this._accountHandle

		System.Boolean boolean2 = System.String.op_Inequality(account_handle, _accountHandle) //(String a, String b)

		if (boolean2 == False)
		    VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.AccountId> _incomingSubscriptionRequests = this._incomingSubscriptionRequests

		    System.String buddy_uri = vx_evt_subscription_t.buddy_uri

		    System.String displayname = vx_evt_subscription_t.displayname
		    VivoxUnity.AccountId accountId = new VivoxUnity.AccountId()

		    accountId..ctor(buddy_uri, displayname) //(String uri, String displayname)

		    _incomingSubscriptionRequests.Enqueue(accountId) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void HandleAccountArchiveMessage(vx_evt_base_t eventMessage)
		ulong local2 = 0
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local5 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant23' (constant value of type System.IntPtr)}, local5) //(IntPtr value1, IntPtr value2)
		vx_evt_account_archive_message_t vx_evt_account_archive_message_t = new vx_evt_account_archive_message_t()

		vx_evt_account_archive_message_t..ctor()
		vx_evt_account_archive_message_t.swigCMemOwn = local2

		[instruction error - managed method being called is null]
		vx_evt_account_archive_message_t.swigCPtr = swigCPtr

		System.Boolean boolean2 = System.String.op_Inequality()

		if (boolean2 == False)

		    System.Boolean boolean3 = System.DateTime.TryParse()

		    if (boolean3 == False)
                goto INSN_18196E7DD
            endif
		    VivoxUnity.Private.AccountArchiveMessage accountArchiveMessage = new VivoxUnity.Private.AccountArchiveMessage()

		    accountArchiveMessage..ctor()
		    accountArchiveMessage.<LoginSession>k__BackingField = this

		    System.String message_id = vx_evt_account_archive_message_t.message_id
		    accountArchiveMessage.<Key>k__BackingField = message_id

		    System.String message_id2 = vx_evt_account_archive_message_t.message_id
		    accountArchiveMessage.<MessageId>k__BackingField = message_id2
		    accountArchiveMessage.<QueryId>k__BackingField = constant66
		    accountArchiveMessage.<ReceivedTime>k__BackingField = constant66
		    accountArchiveMessage.<Message>k__BackingField = constant76
		    System.Boolean local23 = constant86 != 0
		    accountArchiveMessage.<Inbound>k__BackingField = local23
		    accountArchiveMessage.<Language>k__BackingField = constant96
		    VivoxUnity.AccountId accountId = new VivoxUnity.AccountId()

		    accountId..ctor()
		    accountArchiveMessage.<RemoteParticipant>k__BackingField = accountId
		    VivoxUnity.ChannelId channelId = new VivoxUnity.ChannelId()

		    channelId..ctor()
		    accountArchiveMessage.<Channel>k__BackingField = channelId
		    VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IAccountArchiveMessage> _accountArchive = this._accountArchive

		    _accountArchive.Enqueue(accountArchiveMessage) //(T item)
		endif
        
		return

		INSN_18196E7DD:
		ulong local30 = 0

		VivoxUnity.VivoxDebug instance = VivoxUnity.VivoxDebug.Instance

		System.Type type = base.GetType()

		System.String name = type.Name

		System.Type type2 = eventMessage.GetType()

		System.String name2 = type2.Name

		System.String string = System.String.Concat(name, ": ", name2, " invalid message: Bad time format") //(String str0, String str1, String str2, String str3)
		ulong local39 = 0

		instance.DebugMessage(string, local39) //(Object message, vx_log_level severity)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void HandleAccountArchiveQueryEnd(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local4 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant20' (constant value of type System.IntPtr)}, local4) //(IntPtr value1, IntPtr value2)
		vx_evt_account_archive_query_end_t vx_evt_account_archive_query_end_t = new vx_evt_account_archive_query_end_t()

		vx_evt_account_archive_query_end_t..ctor()
		vx_evt_account_archive_query_end_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_evt_account_archive_query_end_t.swigCPtr = swigCPtr

		System.Boolean boolean2 = System.String.op_Inequality()

		if (boolean2 == False)
		    VivoxUnity.Private.ArchiveQueryResult _accountArchiveResult = this._accountArchiveResult
		    System.String QueryId = _accountArchiveResult.<QueryId>k__BackingField

		    System.String query_id = vx_evt_account_archive_query_end_t.query_id

		    System.Boolean boolean3 = System.String.op_Inequality(QueryId, query_id) //(String a, String b)

		    if (boolean3 == False)
		        VivoxUnity.Private.ArchiveQueryResult _accountArchiveResult2 = this._accountArchiveResult

		        if (_accountArchiveResult2.<Running>k__BackingField != False)
		            VivoxUnity.Private.ArchiveQueryResult archiveQueryResult = new VivoxUnity.Private.ArchiveQueryResult()

		            archiveQueryResult..ctor(vx_evt_account_archive_query_end_t) //(vx_evt_account_archive_query_end_t evt)
		            this._accountArchiveResult = archiveQueryResult
		            System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		            if (propertyChanged != 0)
		                System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		                propertyChangedEventArgs..ctor("AccountArchiveResult") //(String propertyName)

		                propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void HandleAccountSendMessageFailed(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local4 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant20' (constant value of type System.IntPtr)}, local4) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		else
		    vx_evt_account_send_message_failed_t vx_evt_account_send_message_failed_t = new vx_evt_account_send_message_failed_t()

		    vx_evt_account_send_message_failed_t..ctor()
		    vx_evt_account_send_message_failed_t.swigCMemOwn = False

		    [instruction error - managed method being called is null]
		    vx_evt_account_send_message_failed_t.swigCPtr = swigCPtr
		endif
        

		this.AssertLoggedIn()

		System.String account_handle = vx_evt_account_send_message_failed_t.account_handle
		System.String _accountHandle = this._accountHandle

		System.Boolean boolean2 = System.String.op_Inequality(account_handle, _accountHandle) //(String a, String b)

		if (boolean2 != False)
            goto INSN_18196F1D5
        endif
		VivoxUnity.Private.DirectedMessageResult _directedMessageResult = this._directedMessageResult
		System.String RequestId = _directedMessageResult.<RequestId>k__BackingField

		System.String request_id = vx_evt_account_send_message_failed_t.request_id

		System.Boolean boolean3 = System.String.op_Inequality(RequestId, request_id) //(String a, String b)

		if (boolean3 != False)
            goto INSN_18196F1D5
        endif
		VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IFailedDirectedTextMessage> _failedDirectedMessages = this._failedDirectedMessages
		VivoxUnity.Private.FailedDirectedTextMessage failedDirectedTextMessage = new VivoxUnity.Private.FailedDirectedTextMessage()

		failedDirectedTextMessage..ctor()

		System.String account_handle2 = vx_evt_account_send_message_failed_t.account_handle
		VivoxUnity.AccountId accountId = new VivoxUnity.AccountId()
		ulong local31 = 0

		accountId..ctor(account_handle2, local31) //(String uri, String displayname)
		failedDirectedTextMessage.<Sender>k__BackingField = accountId

		System.String request_id2 = vx_evt_account_send_message_failed_t.request_id
		failedDirectedTextMessage.<RequestId>k__BackingField = request_id2
		failedDirectedTextMessage.<StatusCode>k__BackingField = constant43

		_failedDirectedMessages.Enqueue(failedDirectedTextMessage) //(T item)

		INSN_18196F1D5:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.String get_AccountHandle()
		System.String _accountHandle = this._accountHandle
		return _accountHandle



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	VivoxUnity.AccountId get_LoginSessionId()
		VivoxUnity.AccountId Key = this.<Key>k__BackingField
		return Key



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	VivoxUnity.ITextToSpeech get_TTS()
		VivoxUnity.ITextToSpeech _ttsSubSystem = this._ttsSubSystem
		return _ttsSubSystem



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	VivoxUnity.IReadOnlyDictionary`2<VivoxUnity.ChannelId,VivoxUnity.IChannelSession> get_ChannelSessions()
		VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions = this._channelSessions
		return _channelSessions



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	VivoxUnity.AccountId get_Key()
		VivoxUnity.AccountId Key = this.<Key>k__BackingField
		return Key



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	VivoxUnity.LoginState get_State()
		VivoxUnity.LoginState _state = this._state
		return _state



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void set_State(VivoxUnity.LoginState value)
		System.Int32 local2 = value.value__

		if (local2 != this._state)

		    if (local2 == 0)
		        VivoxUnity.Client _client = this._client
		        VivoxUnity.AccountId Key = this.<Key>k__BackingField
		        VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.ILoginSession,VivoxUnity.Private.LoginSession> _loginSessions = _client._loginSessions

		        System.Boolean boolean = _loginSessions.Remove(Key) //(TK key)
		        VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions = this._channelSessions

		        _channelSessions.Clear()
		        VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.IPresenceSubscription,VivoxUnity.Private.PresenceSubscription> _presenceSubscriptions = this._presenceSubscriptions

		        _presenceSubscriptions.Clear()
		        VivoxUnity.Common.ReadWriteHashSet`1<VivoxUnity.AccountId> _allowedSubscriptions = this._allowedSubscriptions

		        _allowedSubscriptions.Clear()
		        VivoxUnity.Common.ReadWriteHashSet`1<VivoxUnity.AccountId> _blockedSubscriptions = this._blockedSubscriptions

		        _blockedSubscriptions.Clear()
		        VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.AccountId> _incomingSubscriptionRequests = this._incomingSubscriptionRequests

		        _incomingSubscriptionRequests.Clear()
		        VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IDirectedTextMessage> _directedMessages = this._directedMessages

		        _directedMessages.Clear()
		        VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IFailedDirectedTextMessage> _failedDirectedMessages = this._failedDirectedMessages

		        _failedDirectedMessages.Clear()
		        VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IAccountArchiveMessage> _accountArchive = this._accountArchive

		        _accountArchive.Clear()
		        ulong local16 = 0

		        VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		        VivoxUnity.VxClient/HandleEventMessage handleEventMessage = new VivoxUnity.VxClient/HandleEventMessage()

		        handleEventMessage..ctor(this, {'Instance_EventMessageReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        instance.remove_EventMessageReceived(handleEventMessage) //(HandleEventMessage value)
		    endif
            
		    System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		    this._state = local2

		    if (propertyChanged == 0)
                goto INSN_181971B78
            endif
		    System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		    propertyChangedEventArgs..ctor("State") //(String propertyName)

		    propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)

		    INSN_181971B78:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void set_IsInjectingAudio(System.Boolean value)

		if (this._isInjectingAudio != value)
		    System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		    this._isInjectingAudio = value

		    if (propertyChanged != 0)
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs..ctor("IsInjectingAudio") //(String propertyName)

		        propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	VivoxUnity.TransmissionMode get_TransmissionType()
		VivoxUnity.TransmissionMode _transmissionType = this._transmissionType
		return _transmissionType



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.IAsyncResult BeginLogin(System.Uri server, System.String accessToken, VivoxUnity.SubscriptionMode subscriptionMode, VivoxUnity.IReadOnlyHashSet`1<VivoxUnity.AccountId> presenceSubscriptions, VivoxUnity.IReadOnlyHashSet`1<VivoxUnity.AccountId> blockedPresenceSubscriptions, VivoxUnity.IReadOnlyHashSet`1<VivoxUnity.AccountId> allowedPresenceSubscriptions, System.AsyncCallback callback)
		System.Int32 local8 = subscriptionMode.value__
		VivoxUnity.Private.LoginSession/<>c__DisplayClass87_0 enumeratorInstance = new VivoxUnity.Private.LoginSession/<>c__DisplayClass87_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.accessToken = accessToken
		System.String accessToken = enumeratorInstance.accessToken
		enumeratorInstance.subscriptionMode = local8

		[instruction error - managed method being called is null]

		if (enumeratorInstance == 0)

		    if (this._state == 0)
		        VivoxUnity.AsyncNoResult asyncNoResult = new VivoxUnity.AsyncNoResult()
		        ulong local14 = 0

		        asyncNoResult.FieldGetter(local14, accessToken, subscriptionMode) //(String typeName, String fieldName, Object& val)
		        asyncNoResult.<Callback>k__BackingField = 0
		        asyncNoResult.<CompletedSynchronously>k__BackingField = False
		        enumeratorInstance.result = asyncNoResult

		        if (this._state != 2)
		            System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		            this._state = 2

		            if (propertyChanged != 0)
		                System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		                propertyChangedEventArgs..ctor("State") //(String propertyName)

		                propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		            endif
                    
		            VivoxUnity.Client _client = this._client
		            System.AsyncCallback asyncCallback = new System.AsyncCallback()

		            asyncCallback..ctor(enumeratorInstance, {'<BeginLogin>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		            System.IAsyncResult iAsyncResult = _client.BeginGetConnectorHandle(server, asyncCallback) //(Uri server, AsyncCallback callback)
		            VivoxUnity.AsyncNoResult result = enumeratorInstance.result
		            return result
		            throw new System.NullReferenceException()
		        endif
                

		        System.Type type = base.GetType()
		        throw new System.NullReferenceException()

		        System.String string = System.String.Concat()
		        System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		        invalidOperationException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void Login(System.String accessToken, System.String connectorHandle, VivoxUnity.AsyncNoResult ar, System.Nullable`1<VivoxUnity.SubscriptionMode> mode)
		VivoxUnity.Private.LoginSession/<>c__DisplayClass90_0 enumeratorInstance = new VivoxUnity.Private.LoginSession/<>c__DisplayClass90_0()

		enumeratorInstance..ctor()
		enumeratorInstance.ar = ar
		vx_req_account_anonymous_login_t vx_req_account_anonymous_login_t = new vx_req_account_anonymous_login_t()

		vx_req_account_anonymous_login_t..ctor()
		System.String _accountHandle = this._accountHandle

		vx_req_account_anonymous_login_t.account_handle = _accountHandle

		vx_req_account_anonymous_login_t.connector_handle = connectorHandle
		ulong local12 = 0
		System.Boolean local13 =  != local12

		vx_req_account_anonymous_login_t.enable_buddies_and_presence = local13
		VivoxUnity.AccountId Key = this.<Key>k__BackingField

		System.String accountName = Key.AccountName

		vx_req_account_anonymous_login_t.acct_name = accountName
		VivoxUnity.AccountId Key2 = this.<Key>k__BackingField
		System.String _displayname = Key2._displayname

		[instruction error - managed method being called is null]

		if (accountName != 0)
		else
		    System.String _displayname2 = Key2._displayname
		endif
        

		vx_req_account_anonymous_login_t.displayname = _displayname2
		VivoxUnity.AccountId Key3 = this.<Key>k__BackingField
		System.String[] _spokenLanguages = Key3._spokenLanguages

		if (_spokenLanguages != 0)
            goto INSN_1819703CA
        endif
		ulong local27 = 0
		System.String[] local28 = new System.String[local27]

		INSN_1819703CA:

		System.String string = System.String.Join(",", local28) //(String separator, String[] value)

		vx_req_account_anonymous_login_t.languages = string

		vx_req_account_anonymous_login_t.access_token = accessToken

		vx_req_account_anonymous_login_t.set_participant_property_frequency()
		enumeratorInstance.request = vx_req_account_anonymous_login_t

		if ( == 0)
            goto INSN_181970447
        endif
		vx_req_account_anonymous_login_t request = enumeratorInstance.request

		VivoxUnity.SubscriptionMode value = .Value
		System.Int32 local38 = value.value__

		request.set_buddy_management_mode()

		INSN_181970447:
		ulong local39 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		vx_req_account_anonymous_login_t request2 = enumeratorInstance.request

		vx_req_base_t vx_req_base_t = vx_req_account_anonymous_login_t.op_Implicit(request2) //(vx_req_account_anonymous_login_t t)
		System.AsyncCallback asyncCallback = new System.AsyncCallback()

		asyncCallback..ctor(enumeratorInstance, {'<Login>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.IAsyncResult iAsyncResult = instance.BeginIssueRequest(vx_req_base_t, asyncCallback) //(vx_req_base_t request, AsyncCallback callback)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void Logout()

		if (vx_req_account_logout_t <= 1)
		    VivoxUnity.LoginState _state = this._state

		    if (_state != 3)
		        System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		        this._state = 3

		        if (propertyChanged != 0)
		            System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		            propertyChangedEventArgs..ctor("State") //(String propertyName)

		            propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		        endif
                
		    endif
            
		    vx_req_account_logout_t vx_req_account_logout_t = new vx_req_account_logout_t()

		    vx_req_account_logout_t..ctor()
		    System.String _accountHandle = this._accountHandle

		    vx_req_account_logout_t.account_handle = _accountHandle
		    ulong local11 = 0

		    VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance

		    vx_req_base_t vx_req_base_t = vx_req_account_logout_t.op_Implicit(vx_req_account_logout_t) //(vx_req_account_logout_t t)
		    ulong local16 = 0

		    System.IAsyncResult iAsyncResult = instance.BeginIssueRequest(vx_req_base_t, local16) //(vx_req_base_t request, AsyncCallback callback)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void EndLogin(System.IAsyncResult result)

		if (result != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (result != 0)

		        if ( == 0)
		        endif
                
		        return
		    endif
            



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	VivoxUnity.IChannelSession GetChannelSession(VivoxUnity.ChannelId channelId)

		if (channelId != 0)
		    System.String _name = channelId._name

		    [instruction error - managed method being called is null]

		    if (ChannelSession != 0)
		        System.String _domain = channelId._domain

		        [instruction error - managed method being called is null]

		        if (ChannelSession != 0)
		            System.String _issuer = channelId._issuer

		            [instruction error - managed method being called is null]

		            if (ChannelSession != 0)
                        goto INSN_18196DEBC
                    endif
		        endif
                

		        this.AssertLoggedIn()
		        VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions = this._channelSessions

		        System.Boolean boolean = _channelSessions.ContainsKey(channelId) //(TK key)

		        if (boolean != False)
                    goto INSN_18196DEA2
                endif
		        System.String _groupHandle = this._groupHandle
		        VivoxUnity.Private.ChannelSession channelSession = new VivoxUnity.Private.ChannelSession()

		        channelSession..ctor(this, channelId, _groupHandle) //(LoginSession loginSession, ChannelId channelId, String groupId)
		        VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions2 = this._channelSessions

		        _channelSessions2.set_Item(channelId, channelSession) //(TK key, TI value)
		        return channelSession

		        INSN_18196DEA2:

		        VivoxUnity.IChannelSession item = _channelSessions2.Item
		    endif
            
		    System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		    argumentNullException..ctor("channelId") //(String paramName)



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void DeleteChannelSession(VivoxUnity.ChannelId channelId)
		VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions = this._channelSessions

		System.Boolean boolean = _channelSessions.ContainsKey(channelId) //(TK key)

		if (boolean != False)
		    VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions2 = this._channelSessions

		    VivoxUnity.IChannelSession item = _channelSessions2.Item

		    if (item == 0)
                goto INSN_18196DB05
            endif
		    VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions3 = this._channelSessions

		    VivoxUnity.IChannelSession item2 = _channelSessions3.Item
		    VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions4 = this._channelSessions

		    VivoxUnity.IChannelSession item3 = _channelSessions4.Item
		    System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		    propertyChangedEventHandler..ctor(this, {'CheckConnection' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		endif
        
		return

		INSN_18196DB05:
		VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions5 = this._channelSessions

		VivoxUnity.IChannelSession item4 = _channelSessions5.Item

		if (item4 == 0)
            goto INSN_18196DCA2
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local16 = 0

		if (item4 == 0)
            goto INSN_18196DCA2
        endif
		ulong local19 = 0

		System.IAsyncResult iAsyncResult = item4.Disconnect(local19) //(AsyncCallback callback)
		ulong local21 = 0
		item4. = 1

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		VivoxUnity.VxClient/HandleEventMessage handleEventMessage = new VivoxUnity.VxClient/HandleEventMessage()

		handleEventMessage..ctor()

		instance.remove_EventMessageReceived(handleEventMessage) //(HandleEventMessage value)
		  = item4.
		System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler2 = new System.ComponentModel.PropertyChangedEventHandler()

		propertyChangedEventHandler2..ctor()
		  = handleEventMessage.

		System.Delegate delegate = System.Delegate.Remove()

		if (delegate == 0)
            goto INSN_18196DC8B
        endif

		if (delegate == 0)
            goto INSN_18196DCC5
        endif

		INSN_18196DC8B:

		if (delegate != item4)
            goto INSN_18196DC60
        endif

		INSN_18196DCA2:
		VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions6 = this._channelSessions

		System.Boolean boolean2 = _channelSessions6.Remove(channelId) //(TK key)
		throw new System.NullReferenceException()

		INSN_18196DCC5:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void WaitDeleteChannelSession(VivoxUnity.ChannelId channelId)
		VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions = this._channelSessions

		VivoxUnity.IChannelSession item = _channelSessions.Item
		VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions2 = this._channelSessions

		VivoxUnity.IChannelSession item2 = _channelSessions2.Item
		System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		propertyChangedEventHandler..ctor(this, {'CheckConnection' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void CheckConnection(System.Object sender, System.ComponentModel.PropertyChangedEventArgs args)

		if (sender == 0)
		else

		    if (PropertyChangedEventHandler == 0)
                goto INSN_18196D70C
            endif
		endif
        
		VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions = this._channelSessions

		VivoxUnity.IChannelSession item = _channelSessions.Item

		if (item != 0)
            goto INSN_18196D6F7
        endif
		VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions2 = this._channelSessions

		VivoxUnity.IChannelSession item2 = _channelSessions2.Item
		System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		propertyChangedEventHandler..ctor(this, {'CheckConnection' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.DeleteChannelSession()

		INSN_18196D6F7:
		return

		INSN_18196D70C:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void AssertLoggedIn()
		return

		System.Type type = base.GetType()
		throw new System.NullReferenceException()

		System.String string = System.String.Concat()
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void AssertLoggedOut()
		return

		System.Type type = base.GetType()
		throw new System.NullReferenceException()

		System.String string = System.String.Concat()
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void ClearTransmittingChannel(VivoxUnity.ChannelId channelId)
		VivoxUnity.ChannelId _transmittingChannel = this._transmittingChannel

		if (_transmittingChannel != 0)

		    [instruction error - managed method being called is null]

		    if (constant2 != 0)
		        this._transmittingChannel = 0
		    endif
            
		    this._transmissionType = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void Cleanup()
		VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions = this._channelSessions

		_channelSessions.Clear()
		VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.IPresenceSubscription,VivoxUnity.Private.PresenceSubscription> _presenceSubscriptions = this._presenceSubscriptions

		_presenceSubscriptions.Clear()
		VivoxUnity.Common.ReadWriteHashSet`1<VivoxUnity.AccountId> _allowedSubscriptions = this._allowedSubscriptions

		_allowedSubscriptions.Clear()
		VivoxUnity.Common.ReadWriteHashSet`1<VivoxUnity.AccountId> _blockedSubscriptions = this._blockedSubscriptions

		_blockedSubscriptions.Clear()
		VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.AccountId> _incomingSubscriptionRequests = this._incomingSubscriptionRequests

		_incomingSubscriptionRequests.Clear()
		VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IDirectedTextMessage> _directedMessages = this._directedMessages

		_directedMessages.Clear()
		VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IFailedDirectedTextMessage> _failedDirectedMessages = this._failedDirectedMessages

		_failedDirectedMessages.Clear()
		VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IAccountArchiveMessage> _accountArchive = this._accountArchive

		_accountArchive.Clear()
		ulong local10 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		VivoxUnity.VxClient/HandleEventMessage handleEventMessage = new VivoxUnity.VxClient/HandleEventMessage()

		handleEventMessage..ctor(this, {'Instance_EventMessageReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		instance.remove_EventMessageReceived(handleEventMessage) //(HandleEventMessage value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void SetTransmissionMode(VivoxUnity.TransmissionMode mode, VivoxUnity.ChannelId singleChannel)
		System.Int32 local4 = mode.value__
		ulong local5 = 0

		if (local4 == 1)

		    if (singleChannel != 0)
		    endif
            
		    this._transmissionType = local4
		    this._transmittingChannel = local5
		    ulong local6 = 0
		    VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions = this._channelSessions

		    System.Collections.Generic.IEnumerator`1<VivoxUnity.IChannelSession> enumerator = _channelSessions.GetEnumerator()

		    if (enumerator == 0)
                goto INSN_1819709B1
            endif

		    if (enumerator == 0)

		        if (enumerator != 0)
		        endwhile
                
		        goto INSN_181970B02
                
		        System.Int64 local12 = 1

		        INSN_1819709B1:
		        ulong local15 = 0

		        if (enumerator == 0)
                    goto INSN_1819709F1
                endif

		        INSN_1819709F1:

		        if (local14 != 0)
                    goto INSN_181970B08
                endif

		        if (local12 == 0)
                    goto INSN_181970A81
                endif

		        if (local15 >= local17)
                    goto INSN_181970A56
                endif
		        local15 += local15

		        if (local15 == local17)
                    goto INSN_181970A96
                endif
		        local15 += 1

		        INSN_181970A56:
		          = local15.

		        if (local15 == 0)
                    goto INSN_181970A81
                endif

		        .SetTransmission()

		        INSN_181970A81:
		        return

		        INSN_181970A96:
		         += constant24
		        local15 += 328
		        local15 += constant33
		        throw new System.NullReferenceException()
		    endif
            
		    System.ArgumentException argumentException = new System.ArgumentException()

		    argumentException..ctor("Setting parameter 'mode' to TransmissionsMode.Single expects a ChannelId for the 'singleChannel' parameter") //(String message)
		    throw new System.NullReferenceException()

		    INSN_181970B02:
		    throw new System.NullReferenceException()

		    INSN_181970B08:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void SetTransmission()
		VivoxUnity.TransmissionMode _transmissionType = this._transmissionType

		if (_transmissionType != 0)

		    if (_transmissionType != 0)

		        if (_transmissionType == 1)
		            VivoxUnity.Private.LoginSession/<>c__DisplayClass132_0 enumeratorInstance = new VivoxUnity.Private.LoginSession/<>c__DisplayClass132_0()

		            enumeratorInstance..ctor()
		            vx_req_sessiongroup_set_tx_all_sessions_t vx_req_sessiongroup_set_tx_all_sessions_t = new vx_req_sessiongroup_set_tx_all_sessions_t()

		            vx_req_sessiongroup_set_tx_all_sessions_t..ctor()
		            enumeratorInstance.request = vx_req_sessiongroup_set_tx_all_sessions_t
		            vx_req_sessiongroup_set_tx_all_sessions_t request = enumeratorInstance.request
		            System.String _groupHandle = this._groupHandle

		            request.sessiongroup_handle = _groupHandle
		            ulong local9 = 0

		            VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		            vx_req_sessiongroup_set_tx_all_sessions_t request2 = enumeratorInstance.request

		            vx_req_base_t vx_req_base_t = vx_req_sessiongroup_set_tx_all_sessions_t.op_Implicit(request2) //(vx_req_sessiongroup_set_tx_all_sessions_t t)
		            System.AsyncCallback asyncCallback = new System.AsyncCallback()

		            asyncCallback..ctor(enumeratorInstance, {'<SetAllSessionsTransmitting>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		            System.IAsyncResult iAsyncResult = instance.BeginIssueRequest(vx_req_base_t, asyncCallback) //(vx_req_base_t request, AsyncCallback callback)
		        endif
                
		        return
		    endif
            
		    VivoxUnity.ChannelId _transmittingChannel = this._transmittingChannel

		    this.SetTransmitting(_transmittingChannel) //(ChannelId channel)
		endif
        
		VivoxUnity.Private.LoginSession/<>c__DisplayClass131_0 enumeratorInstance2 = new VivoxUnity.Private.LoginSession/<>c__DisplayClass131_0()

		enumeratorInstance2..ctor()
		vx_req_sessiongroup_set_tx_no_session_t vx_req_sessiongroup_set_tx_no_session_t = new vx_req_sessiongroup_set_tx_no_session_t()

		vx_req_sessiongroup_set_tx_no_session_t..ctor()
		enumeratorInstance2.request = vx_req_sessiongroup_set_tx_no_session_t
		vx_req_sessiongroup_set_tx_no_session_t request3 = enumeratorInstance2.request
		System.String _groupHandle2 = this._groupHandle

		request3.sessiongroup_handle = _groupHandle2
		ulong local28 = 0

		VivoxUnity.VxClient instance2 = VivoxUnity.VxClient.Instance
		vx_req_sessiongroup_set_tx_no_session_t request4 = enumeratorInstance2.request

		vx_req_base_t vx_req_base_t2 = vx_req_sessiongroup_set_tx_no_session_t.op_Implicit(request4) //(vx_req_sessiongroup_set_tx_no_session_t t)
		System.AsyncCallback asyncCallback2 = new System.AsyncCallback()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void SetTransmitting(VivoxUnity.ChannelId channel)
		VivoxUnity.Private.LoginSession/<>c__DisplayClass130_0 enumeratorInstance = new VivoxUnity.Private.LoginSession/<>c__DisplayClass130_0()

		enumeratorInstance..ctor()
		vx_req_sessiongroup_set_tx_session_t vx_req_sessiongroup_set_tx_session_t = new vx_req_sessiongroup_set_tx_session_t()

		vx_req_sessiongroup_set_tx_session_t..ctor()
		enumeratorInstance.request = vx_req_sessiongroup_set_tx_session_t
		VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession> _channelSessions = this._channelSessions
		vx_req_sessiongroup_set_tx_session_t request = enumeratorInstance.request
		ulong local8 = 0

		if (local8 < local9)
		    local8 += local8

		    if (local8 == local9)
                goto INSN_181970F30
            endif
		    local8 += 1
		endif
        
		  = local8.

		request.session_handle = local8
		this._transmittingChannel = channel
		ulong local13 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		vx_req_sessiongroup_set_tx_session_t request2 = enumeratorInstance.request

		vx_req_base_t vx_req_base_t = vx_req_sessiongroup_set_tx_session_t.op_Implicit(request2) //(vx_req_sessiongroup_set_tx_session_t t)
		System.AsyncCallback asyncCallback = new System.AsyncCallback()

		asyncCallback..ctor(enumeratorInstance, {'<SetTransmitting>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.IAsyncResult iAsyncResult = instance.BeginIssueRequest(vx_req_base_t, asyncCallback) //(vx_req_base_t request, AsyncCallback callback)
		return

		INSN_181970F30:
		vx_req_base_t += vx_req_base_t
		iAsyncResult += constant14
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void SetNoSessionTransmitting()
		VivoxUnity.Private.LoginSession/<>c__DisplayClass131_0 enumeratorInstance = new VivoxUnity.Private.LoginSession/<>c__DisplayClass131_0()

		enumeratorInstance..ctor()
		vx_req_sessiongroup_set_tx_no_session_t vx_req_sessiongroup_set_tx_no_session_t = new vx_req_sessiongroup_set_tx_no_session_t()

		vx_req_sessiongroup_set_tx_no_session_t..ctor()
		enumeratorInstance.request = vx_req_sessiongroup_set_tx_no_session_t
		vx_req_sessiongroup_set_tx_no_session_t request = enumeratorInstance.request
		System.String _groupHandle = this._groupHandle

		request.sessiongroup_handle = _groupHandle
		ulong local9 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		vx_req_sessiongroup_set_tx_no_session_t request2 = enumeratorInstance.request

		vx_req_base_t vx_req_base_t = vx_req_sessiongroup_set_tx_no_session_t.op_Implicit(request2) //(vx_req_sessiongroup_set_tx_no_session_t t)
		System.AsyncCallback asyncCallback = new System.AsyncCallback()

		asyncCallback..ctor(enumeratorInstance, {'<SetNoSessionTransmitting>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.IAsyncResult iAsyncResult = instance.BeginIssueRequest(vx_req_base_t, asyncCallback) //(vx_req_base_t request, AsyncCallback callback)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession
	System.Void SetAllSessionsTransmitting()
		VivoxUnity.Private.LoginSession/<>c__DisplayClass132_0 enumeratorInstance = new VivoxUnity.Private.LoginSession/<>c__DisplayClass132_0()

		enumeratorInstance..ctor()
		vx_req_sessiongroup_set_tx_all_sessions_t vx_req_sessiongroup_set_tx_all_sessions_t = new vx_req_sessiongroup_set_tx_all_sessions_t()

		vx_req_sessiongroup_set_tx_all_sessions_t..ctor()
		enumeratorInstance.request = vx_req_sessiongroup_set_tx_all_sessions_t
		vx_req_sessiongroup_set_tx_all_sessions_t request = enumeratorInstance.request
		System.String _groupHandle = this._groupHandle

		request.sessiongroup_handle = _groupHandle
		ulong local8 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		vx_req_sessiongroup_set_tx_all_sessions_t request2 = enumeratorInstance.request

		vx_req_base_t vx_req_base_t = vx_req_sessiongroup_set_tx_all_sessions_t.op_Implicit(request2) //(vx_req_sessiongroup_set_tx_all_sessions_t t)
		System.AsyncCallback asyncCallback = new System.AsyncCallback()

		asyncCallback..ctor(enumeratorInstance, {'<SetAllSessionsTransmitting>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.IAsyncResult iAsyncResult = instance.BeginIssueRequest(vx_req_base_t, asyncCallback) //(vx_req_base_t request, AsyncCallback callback)
		return
		throw new System.NullReferenceException()


