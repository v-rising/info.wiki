Type: EOSUtils


	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils
	static System.Void CreateSession(Epic.OnlineServices.Platform.PlatformInterface platformInterface, System.String sessionName, System.Action`1<System.Double> setNextSessionUpdate)
		ulong local3 = 0
		ProjectM.Auth.EOSUtils/<>c__DisplayClass0_0 enumeratorInstance = new ProjectM.Auth.EOSUtils/<>c__DisplayClass0_0()

		enumeratorInstance..ctor()
		enumeratorInstance.sessionName = sessionName
		enumeratorInstance.setNextSessionUpdate = setNextSessionUpdate

		UnityEngine.Debug.Log(" -- EOS - Entering CreateSession") //(Object message)

		Epic.OnlineServices.Sessions.SessionsInterface sessionsInterface = platformInterface.GetSessionsInterface()
		enumeratorInstance.sessionInterface = sessionsInterface
		Epic.OnlineServices.Sessions.SessionsInterface sessionInterface = enumeratorInstance.sessionInterface
		ulong local11 = 0

		System.Boolean boolean = Epic.OnlineServices.Handle.op_Equality(sessionInterface, local11) //(Handle lhs, Handle rhs)

		if (boolean == False)
		    ulong local13 = 0

		    ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings
		    System.Int32 maxConnectedUsers = serverHostSettings.MaxConnectedUsers
		    Epic.OnlineServices.Sessions.CreateSessionModificationOptions createSessionModificationOptions = new Epic.OnlineServices.Sessions.CreateSessionModificationOptions()

		    createSessionModificationOptions..ctor()
		    System.String sessionName = enumeratorInstance.sessionName
		    createSessionModificationOptions.<SessionName>k__BackingField = sessionName
		    createSessionModificationOptions.<BucketId>k__BackingField = "PvP:EU:VRisingWorld01"
		    createSessionModificationOptions.<LocalUserId>k__BackingField = local3
		    createSessionModificationOptions.<MaxPlayers>k__BackingField = maxConnectedUsers
		    createSessionModificationOptions.<PresenceEnabled>k__BackingField = local3
		    Epic.OnlineServices.Sessions.SessionsInterface sessionInterface2 = enumeratorInstance.sessionInterface

		    Epic.OnlineServices.Result result = sessionInterface2.CreateSessionModification(createSessionModificationOptions, local3) //(CreateSessionModificationOptions options, SessionModification& outSessionModificationHandle)
		    System.Int32 local23 = result.value__

		    System.String string = System.String.Format(" -- EOS - CreateSessionModification result: {0}", result) //(String format, Object arg0)

		    UnityEngine.Debug.Log(string) //(Object message)

		    if (local23 == 0)
		        Epic.OnlineServices.Sessions.SessionModificationSetJoinInProgressAllowedOptions sessionModificationSetJoinInProgressAllowedOptions = new Epic.OnlineServices.Sessions.SessionModificationSetJoinInProgressAllowedOptions()

		        sessionModificationSetJoinInProgressAllowedOptions..ctor()
		        sessionModificationSetJoinInProgressAllowedOptions.<AllowJoinInProgress>k__BackingField = True

		        Epic.OnlineServices.Result result2 = local3.SetJoinInProgressAllowed(sessionModificationSetJoinInProgressAllowedOptions) //(SessionModificationSetJoinInProgressAllowedOptions options)
		        Epic.OnlineServices.Sessions.SessionModificationSetPermissionLevelOptions sessionModificationSetPermissionLevelOptions = new Epic.OnlineServices.Sessions.SessionModificationSetPermissionLevelOptions()

		        sessionModificationSetPermissionLevelOptions..ctor()
		        sessionModificationSetPermissionLevelOptions.<PermissionLevel>k__BackingField = local3

		        Epic.OnlineServices.Result result3 = local3.SetPermissionLevel(sessionModificationSetPermissionLevelOptions) //(SessionModificationSetPermissionLevelOptions options)
		        Epic.OnlineServices.Sessions.SessionModificationSetInvitesAllowedOptions sessionModificationSetInvitesAllowedOptions = new Epic.OnlineServices.Sessions.SessionModificationSetInvitesAllowedOptions()

		        sessionModificationSetInvitesAllowedOptions..ctor()
		        sessionModificationSetInvitesAllowedOptions.<InvitesAllowed>k__BackingField = local3

		        Epic.OnlineServices.Result result4 = local3.SetInvitesAllowed(sessionModificationSetInvitesAllowedOptions) //(SessionModificationSetInvitesAllowedOptions options)
		        Epic.OnlineServices.Sessions.AttributeData attributeData = new Epic.OnlineServices.Sessions.AttributeData()

		        attributeData..ctor()
		        attributeData.<Key>k__BackingField = "PASSWORD"
		        Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()

		        attributeDataValue..ctor()

		        ..ctor()

		        attributeDataValue.AsBool = local3
		        attributeData.<Value>k__BackingField = attributeDataValue
		        System.Int32 1 = 1

		        Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions sessionModificationAddAttributeOptions = ProjectM.Auth.EOSUtils.CreateSessionModificationAddAttributeOptions(1, attributeData) //(SessionAttributeAdvertisementType advertise, AttributeData attributeData)

		        Epic.OnlineServices.Result result5 = local3.AddAttribute(sessionModificationAddAttributeOptions) //(SessionModificationAddAttributeOptions options)
		        Epic.OnlineServices.Sessions.AttributeData attributeData2 = new Epic.OnlineServices.Sessions.AttributeData()

		        attributeData2..ctor()
		        attributeData2.<Key>k__BackingField = "CUSTOM_STRING"
		        Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue2 = new Epic.OnlineServices.Sessions.AttributeDataValue()

		        attributeDataValue2..ctor()

		        attributeDataValue2.AsUtf8 = "Value"
		        attributeData2.<Value>k__BackingField = attributeDataValue2
		        System.Int32 1 = 1

		        Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions sessionModificationAddAttributeOptions2 = ProjectM.Auth.EOSUtils.CreateSessionModificationAddAttributeOptions(1, attributeData2) //(SessionAttributeAdvertisementType advertise, AttributeData attributeData)

		        Epic.OnlineServices.Result result6 = local3.AddAttribute(sessionModificationAddAttributeOptions2) //(SessionModificationAddAttributeOptions options)
		        System.Int32 constant97 = 123
		        System.Int32 1 = 1

		        Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions sessionModificationAddAttributeOptions3 = ProjectM.Auth.EOSUtils.CreateCustomAttribute("IN_GAME_DAYS", {'constant97' (constant value of type System.Int64)}, 1) //(String key, Int64 value, SessionAttributeAdvertisementType advertise)

		        Epic.OnlineServices.Result result7 = local3.AddAttribute(sessionModificationAddAttributeOptions3) //(SessionModificationAddAttributeOptions options)
		        System.Int32 constant101 = 25
		        System.Int32 1 = 1

		        Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions sessionModificationAddAttributeOptions4 = ProjectM.Auth.EOSUtils.CreateCustomAttribute("CASTLES", {'constant101' (constant value of type System.Int64)}, 1) //(String key, Int64 value, SessionAttributeAdvertisementType advertise)

		        Epic.OnlineServices.Result result8 = local3.AddAttribute(sessionModificationAddAttributeOptions4) //(SessionModificationAddAttributeOptions options)
		        System.Int32 1 = 1

		        Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions sessionModificationAddAttributeOptions5 = ProjectM.Auth.EOSUtils.CreateCustomAttribute()

		        Epic.OnlineServices.Result result9 = local3.AddAttribute(sessionModificationAddAttributeOptions5) //(SessionModificationAddAttributeOptions options)
		        ulong local69 = 0

		        System.Double realtimeSinceStartupAsDouble = UnityEngine.Time.realtimeSinceStartupAsDouble
		        System.Int32 1 = 1

		        Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions sessionModificationAddAttributeOptions6 = ProjectM.Auth.EOSUtils.CreateCustomAttribute("UPTIME", realtimeSinceStartupAsDouble, 1) //(String key, Double value, SessionAttributeAdvertisementType advertise)

		        Epic.OnlineServices.Result result10 = local3.AddAttribute(sessionModificationAddAttributeOptions6) //(SessionModificationAddAttributeOptions options)
		        ulong local76 = 0
		        System.Int32 constant111 = 25

		        Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions sessionModificationAddAttributeOptions7 = ProjectM.Auth.EOSUtils.CreateCustomAttribute("NOT_ADVERTISED", {'constant111' (constant value of type System.Int64)}, local76) //(String key, Int64 value, SessionAttributeAdvertisementType advertise)

		        Epic.OnlineServices.Result result11 = local3.AddAttribute(sessionModificationAddAttributeOptions7) //(SessionModificationAddAttributeOptions options)
		        Epic.OnlineServices.Sessions.UpdateSessionOptions updateSessionOptions = new Epic.OnlineServices.Sessions.UpdateSessionOptions()

		        updateSessionOptions..ctor()
		        updateSessionOptions.<SessionModificationHandle>k__BackingField = local3

		        UnityEngine.Debug.Log(" -- EOS - About to UpdateSession ...") //(Object message)
		        Epic.OnlineServices.Sessions.SessionsInterface sessionInterface3 = enumeratorInstance.sessionInterface
		        Epic.OnlineServices.Sessions.OnUpdateSessionCallback onUpdateSessionCallback = new Epic.OnlineServices.Sessions.OnUpdateSessionCallback()

		        onUpdateSessionCallback..ctor(enumeratorInstance, {'<CreateSession>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        ulong local86 = 0

		        sessionInterface3.UpdateSession(updateSessionOptions, local86, onUpdateSessionCallback) //(UpdateSessionOptions options, Object clientData, OnUpdateSessionCallback completionDelegate)
		    endif
            
		    return
		endif
        

		UnityEngine.Debug.LogWarning(" -- EOS - GetSessionsInterface Failed!") //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils
	static System.Void SearchSessions(Epic.OnlineServices.Platform.PlatformInterface platformInterface, System.Action onSearchResult)

		Epic.OnlineServices.Sessions.SessionsInterface sessionsInterface = platformInterface.GetSessionsInterface()
		ulong local6 = 0

		System.Boolean boolean = Epic.OnlineServices.Handle.op_Equality(sessionsInterface, local6) //(Handle lhs, Handle rhs)

		if (boolean == False)
		    Epic.OnlineServices.Sessions.CreateSessionSearchOptions createSessionSearchOptions = new Epic.OnlineServices.Sessions.CreateSessionSearchOptions()

		    createSessionSearchOptions..ctor()
		    createSessionSearchOptions.<MaxSearchResults>k__BackingField = 10000

		    Epic.OnlineServices.Result result = sessionsInterface.CreateSessionSearch()

		    if (result == 0)
		        Epic.OnlineServices.Sessions.SessionSearchSetParameterOptions sessionSearchSetParameterOptions = new Epic.OnlineServices.Sessions.SessionSearchSetParameterOptions()

		        sessionSearchSetParameterOptions..ctor()
		        sessionSearchSetParameterOptions.<ComparisonOp>k__BackingField = 4
		        Epic.OnlineServices.Sessions.AttributeData attributeData = new Epic.OnlineServices.Sessions.AttributeData()

		        attributeData..ctor()
		        attributeData.<Key>k__BackingField = "Days"
		        System.Int32 constant26 = 100

		        Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = Epic.OnlineServices.Sessions.AttributeDataValue.op_Implicit({'constant26' (constant value of type System.Int64)}) //(Int64 value)
		        attributeData.<Value>k__BackingField = attributeDataValue
		        sessionSearchSetParameterOptions.<Parameter>k__BackingField = attributeData

		        Epic.OnlineServices.Result result2 = local2.SetParameter(sessionSearchSetParameterOptions) //(SessionSearchSetParameterOptions options)
		        Epic.OnlineServices.Sessions.SessionSearchSetParameterOptions sessionSearchSetParameterOptions2 = new Epic.OnlineServices.Sessions.SessionSearchSetParameterOptions()

		        sessionSearchSetParameterOptions2..ctor()
		        sessionSearchSetParameterOptions2.<ComparisonOp>k__BackingField = 0
		        Epic.OnlineServices.Sessions.AttributeData attributeData2 = new Epic.OnlineServices.Sessions.AttributeData()

		        attributeData2..ctor()
		        attributeData2.<Key>k__BackingField = "Region"

		        Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue2 = Epic.OnlineServices.Sessions.AttributeDataValue.op_Implicit("Europe") //(String value)
		        attributeData2.<Value>k__BackingField = attributeDataValue2
		        sessionSearchSetParameterOptions2.<Parameter>k__BackingField = attributeData2

		        Epic.OnlineServices.Result result3 = local2.SetParameter(sessionSearchSetParameterOptions2) //(SessionSearchSetParameterOptions options)
		        Epic.OnlineServices.Sessions.SessionSearchFindOptions sessionSearchFindOptions = new Epic.OnlineServices.Sessions.SessionSearchFindOptions()

		        sessionSearchFindOptions..ctor()
		        Epic.OnlineServices.Sessions.SessionSearchOnFindCallback <>9__1_0 = ProjectM.Auth.EOSUtils/<>c.<>9__1_0

		        if (<>9__1_0 == 0)
		            ProjectM.Auth.EOSUtils/<>c <>c = ProjectM.Auth.EOSUtils/<>c.<>9
		            Epic.OnlineServices.Sessions.SessionSearchOnFindCallback sessionSearchOnFindCallback = new Epic.OnlineServices.Sessions.SessionSearchOnFindCallback()

		            sessionSearchOnFindCallback..ctor(<>c, {'<SearchSessions>b__1_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		             += 8
		            ProjectM.Auth.EOSUtils/<>c.<>9 = sessionSearchOnFindCallback
		        endif
                
		        ulong local35 = 0

		        local2.Find(sessionSearchFindOptions, local35, <>9__1_0) //(SessionSearchFindOptions options, Object clientData, SessionSearchOnFindCallback completionDelegate)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils
	static System.Void InviteToSession(Epic.OnlineServices.Platform.PlatformInterface platformInterface, Epic.OnlineServices.ProductUserId targetUserId)

		Epic.OnlineServices.Sessions.SessionsInterface sessionsInterface = platformInterface.GetSessionsInterface()
		ulong local5 = 0

		System.Boolean boolean = Epic.OnlineServices.Handle.op_Equality(sessionsInterface, local5) //(Handle lhs, Handle rhs)

		if (boolean == False)

		    [instruction error - managed method being called is null]
		    Epic.OnlineServices.ProductUserId productUserId = new Epic.OnlineServices.ProductUserId()

		    productUserId..ctor(local8) //(IntPtr innerHandle)
		    Epic.OnlineServices.Sessions.SendInviteOptions sendInviteOptions = new Epic.OnlineServices.Sessions.SendInviteOptions()

		    sendInviteOptions..ctor()
		    sendInviteOptions.<LocalUserId>k__BackingField = productUserId
		    sendInviteOptions.<SessionName>k__BackingField = ""
		    sendInviteOptions.<TargetUserId>k__BackingField = targetUserId
		    Epic.OnlineServices.Sessions.OnSendInviteCallback <>9__2_0 = ProjectM.Auth.EOSUtils/<>c.<>9__2_0

		    if (<>9__2_0 == 0)
		        ProjectM.Auth.EOSUtils/<>c <>c = ProjectM.Auth.EOSUtils/<>c.<>9
		        Epic.OnlineServices.Sessions.OnSendInviteCallback onSendInviteCallback = new Epic.OnlineServices.Sessions.OnSendInviteCallback()

		        onSendInviteCallback..ctor(<>c, {'<InviteToSession>b__2_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 16
		        ProjectM.Auth.EOSUtils/<>c.<>9 = onSendInviteCallback
		    endif
            
		    ulong local19 = 0

		    sessionsInterface.SendInvite(sendInviteOptions, local19, <>9__2_0) //(SendInviteOptions options, Object clientData, OnSendInviteCallback completionDelegate)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils
	static Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions CreateCustomAttribute(System.String key, System.Boolean value, Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType advertise)
		System.Int32 local3 = advertise.value__
		Epic.OnlineServices.Sessions.AttributeData attributeData = new Epic.OnlineServices.Sessions.AttributeData()

		attributeData..ctor()
		attributeData.<Key>k__BackingField = key
		Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()

		attributeDataValue..ctor()
		ulong local8 = 0

		..ctor(value) //(T value)

		attributeDataValue.AsBool = local8
		attributeData.<Value>k__BackingField = attributeDataValue

		Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions sessionModificationAddAttributeOptions = ProjectM.Auth.EOSUtils.CreateSessionModificationAddAttributeOptions()
		return sessionModificationAddAttributeOptions
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils
	static Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions CreateCustomAttribute(System.String key, System.String value, Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType advertise)
		System.Int32 local3 = advertise.value__
		Epic.OnlineServices.Sessions.AttributeData attributeData = new Epic.OnlineServices.Sessions.AttributeData()

		attributeData..ctor()
		attributeData.<Key>k__BackingField = key
		Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()

		attributeDataValue..ctor()

		attributeDataValue.AsUtf8 = value
		attributeData.<Value>k__BackingField = attributeDataValue

		Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions sessionModificationAddAttributeOptions = ProjectM.Auth.EOSUtils.CreateSessionModificationAddAttributeOptions()
		return sessionModificationAddAttributeOptions
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils
	static Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions CreateCustomAttribute(System.String key, System.Int64 value, Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType advertise)
		System.Int32 local3 = advertise.value__
		Epic.OnlineServices.Sessions.AttributeData attributeData = new Epic.OnlineServices.Sessions.AttributeData()

		attributeData..ctor()
		attributeData.<Key>k__BackingField = key
		Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()

		attributeDataValue..ctor()
		ulong local8 = 0

		..ctor(value) //(T value)

		attributeDataValue.AsInt64 = local8
		attributeData.<Value>k__BackingField = attributeDataValue

		Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions sessionModificationAddAttributeOptions = ProjectM.Auth.EOSUtils.CreateSessionModificationAddAttributeOptions()
		return sessionModificationAddAttributeOptions
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils
	static Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions CreateCustomAttribute(System.String key, System.Double value, Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType advertise)
		System.Int32 local3 = advertise.value__
		Epic.OnlineServices.Sessions.AttributeData attributeData = new Epic.OnlineServices.Sessions.AttributeData()

		attributeData..ctor()
		attributeData.<Key>k__BackingField = key
		Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()
		ulong local7 = 0

		attributeDataValue..ctor()
		ulong local8 = 0

		..ctor(local7) //(T value)

		attributeDataValue.AsDouble = local8
		attributeData.<Value>k__BackingField = attributeDataValue

		Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions sessionModificationAddAttributeOptions = ProjectM.Auth.EOSUtils.CreateSessionModificationAddAttributeOptions()
		return sessionModificationAddAttributeOptions
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils
	static Epic.OnlineServices.Sessions.AttributeData CreateAttributeData(System.String key, System.Boolean value)
		Epic.OnlineServices.Sessions.AttributeData attributeData = new Epic.OnlineServices.Sessions.AttributeData()

		attributeData..ctor()
		attributeData.<Key>k__BackingField = key
		Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()

		attributeDataValue..ctor()
		ulong local6 = 0

		..ctor(value) //(T value)

		attributeDataValue.AsBool = local6
		attributeData.<Value>k__BackingField = attributeDataValue
		return attributeData
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils
	static Epic.OnlineServices.Sessions.AttributeData CreateAttributeData(System.String key, System.String value)
		Epic.OnlineServices.Sessions.AttributeData attributeData = new Epic.OnlineServices.Sessions.AttributeData()

		attributeData..ctor()
		attributeData.<Key>k__BackingField = key
		Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()

		attributeDataValue..ctor()

		attributeDataValue.AsUtf8 = value
		attributeData.<Value>k__BackingField = attributeDataValue
		return attributeData
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils
	static Epic.OnlineServices.Sessions.AttributeData CreateAttributeData(System.String key, System.Int64 value)
		Epic.OnlineServices.Sessions.AttributeData attributeData = new Epic.OnlineServices.Sessions.AttributeData()

		attributeData..ctor()
		attributeData.<Key>k__BackingField = key
		Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()

		attributeDataValue..ctor()
		ulong local6 = 0

		..ctor(value) //(T value)

		attributeDataValue.AsInt64 = local6
		attributeData.<Value>k__BackingField = attributeDataValue
		return attributeData
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils
	static Epic.OnlineServices.Sessions.AttributeData CreateAttributeData(System.String key, System.Double value)
		Epic.OnlineServices.Sessions.AttributeData attributeData = new Epic.OnlineServices.Sessions.AttributeData()

		attributeData..ctor()
		attributeData.<Key>k__BackingField = key
		Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()
		ulong local5 = 0

		attributeDataValue..ctor()
		ulong local6 = 0

		..ctor(local5) //(T value)

		attributeDataValue.AsDouble = local6
		attributeData.<Value>k__BackingField = attributeDataValue
		return attributeData
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils
	static Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions CreateSessionModificationAddAttributeOptions(Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType advertise, Epic.OnlineServices.Sessions.AttributeData attributeData)
		System.Int32 local2 = advertise.value__
		Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions sessionModificationAddAttributeOptions = new Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions()

		sessionModificationAddAttributeOptions..ctor()
		sessionModificationAddAttributeOptions.<SessionAttribute>k__BackingField = attributeData
		sessionModificationAddAttributeOptions.<AdvertisementType>k__BackingField = local2
		return sessionModificationAddAttributeOptions
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils
	static Epic.OnlineServices.Sessions.AttributeDataValue CreateBoolAttribute(System.Boolean value)
		Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()

		attributeDataValue..ctor()
		ulong local3 = 0

		..ctor(value) //(T value)

		attributeDataValue.AsBool = local3
		return attributeDataValue
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils
	static Epic.OnlineServices.Sessions.AttributeDataValue CreateStringAttribute(System.String value)
		Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()

		attributeDataValue..ctor()

		attributeDataValue.AsUtf8 = value
		return attributeDataValue
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils
	static Epic.OnlineServices.Sessions.AttributeDataValue CreateInt64Attribute(System.Int64 value)
		Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()

		attributeDataValue..ctor()
		ulong local3 = 0

		..ctor(value) //(T value)

		attributeDataValue.AsInt64 = local3
		return attributeDataValue
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils
	static Epic.OnlineServices.Sessions.AttributeDataValue CreateDoubleAttribute(System.Double value)
		Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()
		ulong local2 = 0

		attributeDataValue..ctor()
		ulong local3 = 0

		..ctor(local2) //(T value)

		attributeDataValue.AsDouble = local3
		return attributeDataValue
		throw new System.NullReferenceException()


