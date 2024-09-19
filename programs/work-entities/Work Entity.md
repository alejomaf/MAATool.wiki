# How to create a Work Entity?

Work entities are the building blocks of a program. They represent the different levels of work that need to be done to achieve the program's objectives. Work entities can be tasks, actions, milestones, or any other unit of work that contributes to the overall project.

Before creating a program, you need to define the depth of the work entities that will be used in the program. To learn more about depth, refer to the section on [depth configuration](https://github.com/alejomaf/MAATool/wiki/work-entities/Work-Entity.md#what-is-the-depth).

To create a work entity, follow these steps:
1. In a program, click on the gray button of the sidebar. This button represents the first level of work entities. In this case, the first level is "Work packages".
   ![Click on the gray button](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/create-work-entity/select_work_entity_type_to_create.png)
2. Click on the "Create new..." button.
   ![Click on Create](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/create-work-entity/create_new_work_entity.png)
3. The only required field is the name of the work entity. Fill in the name and click on "Create". Then you will be redirected to the work entity view with the new work entity created.
   ![Fill in the name](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/create-work-entity/work_entity_created.png)

# What can I do with a Work Entity?

## How to create representative users?

For creating a representative user ([What is a representative user?](https://github.com/alejomaf/MAATool/wiki/users/User.md#about-users)), follow these steps:
1. Open the work entity menu, which is on the left side of the sidebar work entity name.
   ![Open the work entity menu](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/click_on_work_entity_menu.png)
2. Click on "Participants".
   ![Click on Users](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/users-in-work-entity/click_on_participants.png)
3. Click on the plus icon to open the submenu. Then click on "Create new representative user".
   ![Click on the plus icon](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/users-in-work-entity/click_on_create_representative_user.png)
4. Fill in the required fields and click on "Create".
    - The required fields are:
        - **Name**: The name of the representative user.
        - **Email**: The email of the representative user.
        - **Role in the program**: The role of the representative user in the program.
        - **Role in the work entity**: The role of the representative user in the work entity.
5. You will see the newly created representative user.
   ![New representative user](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/users-in-work-entity/click_on_the_user_just_created.png)
6. You can click on the user to see more details.
   ![User details](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/users-in-work-entity/user_information_in_work_entity.png)

## How to create stakeholders?

For creating stakeholders ([What is a stakeholder?](https://github.com/alejomaf/MAATool/wiki/stakeholders/Stakeholder.md#about-stakeholders)), follow these steps:
1. Open the work entity menu, which is on the left side of the sidebar work entity name.
   ![Open the work entity menu](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/click_on_work_entity_menu.png)
2. Click on "Stakeholders".
   ![Click on Stakeholders](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/stakeholders-in-work-entity/click_on_stakeholder.png)
3. Click on the plus icon to open the submenu. Then click on "Create new representative stakeholder".
   ![Click on the plus icon](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/stakeholders-in-work-entity/click_on_create_representative_stakeholder.png)
4. Fill in the required fields and click on "Create".
    - The required fields are:
        - **Name**: The name of the stakeholder.
        - **Role in the program**: The role of the stakeholder in the program.
        - **Role in the work entity**: The role of the stakeholder in the work entity.
        - **Owner**: The owner of the stakeholder. It can be a user of the program, you, or you can create a new user.

# What is the depth?

The depth is a key concept inside MAATool. It defines the different levels of work entities inside a program.

Work entities are contained within a program, and work entities can contain other work entities. This nesting of work entities is what we call the depth.

![Work entities contained by a program](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/work_entities_contained_by_program.png)

This depth can be defined at the program level and at the work entity level. The depth of a program defines the maximum depth of the work entities that can be created inside the program. The depth of a work entity defines the maximum depth of the work entities that can be created inside that work entity.

![Depth](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/depth_configuration.png)

## How to configure the depth of a program?

To configure the depth of a program, follow these steps:

1. In the program details page, click on the bottom left corner where it says "Management".
   ![Click on Management](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/set-depth-in-program/click_on_program_management.png)
2. On the management page, click on the "Work Entity Types" tab.
   ![Click on Work entity type](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/set-depth-in-program/click_on_work_entity_types_config.png)
3. Set the name of the work entity type. The depth will automatically be set to the next number available. This name must be written in plural. Then click on "Create".
   ![Set the work entity type](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/set-depth-in-program/create_new_work_entity_type.png)
4. Refresh the page ([How to refresh the page?](https://www.wikihow.com/Refresh-a-Page)) and you will see the new work entity type created.
   ![New work entity type](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/set-depth-in-program/work_entity_type_created.png)

## How to configure the depth of a work entity?

To configure the depth of a work entity, follow these steps:

1. Open the work entity menu, which is on the left side of the sidebar work entity name.
   ![Open the work entity menu](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/click_on_work_entity_menu.png)
2. Click on the "Configuration" option.
   ![Click on Configuration](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/set-depth-in-work-entity/click_on_work_entity_configuration.png)
3. Set the name of the work entity type. The depth will automatically be set to the next number available. This name must be written in plural. Then click on "Create".
    - **CAUTION**: The first work entity type must be the same as the program work entity type if you don't want to rename it. The next work entity types can be different.
      ![Set the work entity type](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/set-depth-in-work-entity/set_own_work_entity_type_group_in_work_entity.png)
4. Refresh the page ([How to refresh the page?](https://www.wikihow.com/Refresh-a-Page)) and you will see the new work entity type created.
   ![New work entity type](https://github.com/alejomaf/MAATool/wiki/programs/work-entities/assets/set-depth-in-work-entity/sub_work_entity_type_created.png)
