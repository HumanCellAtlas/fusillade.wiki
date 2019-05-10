# What is Fusillade


Fusillade is a service for managing user authentication and authorization. 

How does it provide authentication. In the DCP it will be used by users to login using different trusted identity providers such as facebook, GitHub, google, or any other OpenID Connect compatible provider. It will also be the authentication point for service to service authentication using google service account credentials.

How does it provide authorization. Fusillade facilitates the ability for components of the DCP grant and restrict users and services access to specific resources. The permissions which a users or service has is managed by fusillade using a policy structure similar to AWS IAM policy documents. The various DCP components are responsible for asking Fusillade if a request is authorized and ensuring the correct permissions are created to answering the authorization question. By default if permissions is denied if not explicitly granted.

Fusillade will be managed by DCP admins who have the ability to grant additional permission and assign additional admins or create different roles for different actions such as granter users permission. Similar to AWS roles, group, resources, and users are used to manage permissions.

# MVP

1. Fusillade Setup/Deployment
    1. As a fusillade developer, I need to gradually test and deploy changes before updating a production system, to prevent introducing breaking changes that affect multiple groups. [https://github.com/HumanCellAtlas/fusillade/issues/8](https://github.com/HumanCellAtlas/fusillade/issues/8) 
    2. As a fusillade operator, I would like to have a gitlab pipeline for fusillade, so that I can include it in the DCP release schedule. [https://github.com/HumanCellAtlas/fusillade/issues/28](https://github.com/HumanCellAtlas/fusillade/issues/28) 
    3. ~~As a fusillade developer, I need to safely deploy a test environment of fusillade without disrupting my production deployment.~~
        1. ~~Fusillade needs to be configurable to allow multiple deployments in the same AWS account.~~
        2. ~~Each deployment needs its own secrets, stage name, and resource names~~
        3. ~~Define deployment name~~
2. Fusillade Configure
    4. As a fusillade admin, I want to know how to setup Fusillade with an OIDC provider, so I can add and remove providers as needed. [https://github.com/HumanCellAtlas/fusillade/issues/30](https://github.com/HumanCellAtlas/fusillade/issues/30) 
    5. ~~As a fusillade admin, I would like to define default permissions assigned to all new users, to simplify the enrollment process of users.~~
    6. ~~As a fusillade developer, I need to provide a default admin setup when deploying fusillade, to configure all other users and add additional admins.~~
3. Updates
    7. As a fusillade developer, I need a process for non destructively updating the cloud directory schema, this will allow me to introduce new attributes and facets as the needs change. [https://github.com/HumanCellAtlas/fusillade/issues/34](https://github.com/HumanCellAtlas/fusillade/issues/34) 
4. Testing
    8. Ensure Fusillade availability by building a
        4. smoke test,
        5. integration test
5. Health - monitoring and alerting facilities in accordance with DCP production practices (GA tech requirements) [https://github.com/HumanCellAtlas/fusillade/issues/35](https://github.com/HumanCellAtlas/fusillade/issues/35) 
    9. As a DCP operator, I need to know the status of Fusillade periodically, this will allow me to monitor and take action in the event service to Fusillade is disrupted.
        6. Define the health check endpoint which returns 200 when the system is operational and 500 when the system has issues.
        7. Implement period health check on AWS cloud directory, auth0, AWS iam policy evaluation service
6. Authentication
    10. As a user, I would like logout, to prevent misuse under my name.
        8. Revoke user credentials
        9. [https://github.com/HumanCellAtlas/fusillade/issues/26](https://github.com/HumanCellAtlas/fusillade/issues/26) 
    11. Should fusillade also handle the verification of the users token?
7. Authorization
    12. As a policy writer, I want to know how to format my policy to restrict access accordingly.
        10. Write the default user policy and the default fusillade admin policy
    13. As an dcp admin, I want to know what permissions a users has.
    14. As a resource developer, I need to know how to represent the actions that can be performed by users, so policies can be written to grant users permission.
    15. As an admin, I need a way to modify user’s policies, to assign an remove permissions.
    16. As a user, I would like to see what permission I have.
    17. As a user, I would like to see what groups i belong to.
    18. As a resource provider, I want policy writers to know what actions can be performed on a resource. Here is an example how AWS s3 defines it’s resource actions. [https://docs.aws.amazon.com/IAM/latest/UserGuide/list_amazons3.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/list_amazons3.html) 
8. As a user of fusillade, I would like to know how to use the API, to integrate me my service with fusillade.
    19. Users
    20. Evaluate policy
    21. Create user
    22. Update user
    23. Disable user
    24. Enable user
    25. Add/remove user from group
        11. Who determines who can be in a group
        12. Group admins
    26. Create group
    27. Update group
    28. Remove group
9. Add documentation on how to configure google and auth0
10. How are users added to a group
    29.  A group owner or Fusillade admin can add/remove users to a group
    30. A group must always have at least one member, and one owner. They can be the same user.

Cloud directory objects



11. Roles
    31. Is created by admins or resource owners
    32. Can be assigned to Users and groups
12. User
    33. Is created on demand
    34. Permissions
        13. View email, status, user policy, roles and groups
            1. Get group returns all of the groups a user is aparts, and all of the groups a group is apart of.
        14. Remove self from groups, and roles
    35. Users can be assigned to multiple roles and groups
13. Group
    36. Who can create a group?
    37. Must have at least one group admin during creating
    38. Can be nested in groups
    39. A group can be assigned to multiple roles and groups
    40. A group can have multiple parent groups
    41. A group can have multiple roles
    42. An owner of the group must be specified when the group is created.
        15. The owner must be an email that users can message to request access to the group
    43. The owner of the group can change and there can be multiple owners.
14. Required Roles
    44. Fusillade Admin Role
        16. Permissions
            2. Add remove roles
            3. assign , unassign roles
            4. Enable and disable users
            5. Create groups
            6. Remove groups
            7. Add users to groups
            8. Add roles to users and groups
            9. Add group admins
    45. Group Admin Role
        17. Permissions
            10. add and remove users from group
            11. assign new group admin
            12. view parent groups 
            13. view roles attached to group
            14. View group policy
        18. A group admin must be an admin of that group to perform actions.
    46. User Roles
        19. Permissions
            15. View email, status, user policy, roles and groups
            16. View user policy
    47. Resource Admin Role
15. A resource shall define roles that can perform actions
16. A resource shall define a document that outlines the actions, resource paths, context parameters and context parameter types.
    48. Example _[https://docs.aws.amazon.com/IAM/latest/UserGuide/list_amazons3.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/list_amazons3.html) _
17. How and where are resource permissions stored?
18. What authorization endpoints do we need?
19. Do we need to store anything when a user logs in?
20. How would we revoke a users authentication
21. How do we restrict access by project?
22. How do we restrict access for a query?
23. How do we restrict downstream service?
    49. None access controlled can only handle public data
    50. Service that are aways need a away to determine user access permissions
    51. 