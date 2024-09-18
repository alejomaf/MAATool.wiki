# How to create a Work Entity?

Work entities are the building blocks of a program. They represent the different levels of work that need to be done to achieve the program's objectives. Work entities can be tasks, actions, milestones, or any other unit of work that contributes to the overall project.

Before creating a program, you need to define the depth of the work entities that will be used in the program. To learn more about depth, refer to the section on [depth configuration](/work-entities/Work-Entity.md#what-is-the-depth).

To create a work entity, follow these steps:
1. In a program, click on the gray button of the sidebar. This button represent the first level of work entities. In this case, the first level is "Work packages".
    ![Click on the gray button](/programs/work-entities/assets/create-work-entity/select_work_entity_type_to_create.png)
2. Click on the "Create new..." button.
    ![Click on Create](/programs/work-entities/assets/create-work-entity/create_new_work_entity.png)
3. The only required field is the name of the work entity. Fill in the name and click on "Create". Then you will be redirected to the work entity view with the new work entity created.
    ![Fill in the name](/programs/work-entities/assets/create-work-entity/work_entity_created.png)

# What can I do with a Work Entity?

## How to create representative users?

For creating a representative user ([What is a representative user?](/users/User.md#about-users)), follow these steps:
1. Open the work entity menu, that is in the left side of the sidebar work entity name.
    ![Open the work entity menu](/programs/work-entities/assets/click_on_work_entity_menu.png)
2. Click on "Users".

## How to create stakeholders?

For creating stakeholders ([What is a stakeholder?](/stakeholders/Stakeholder.md#about-stakeholders)), follow these steps:
1. Open the work entity menu, that is in the left side of the sidebar work entity name.
    ![Open the work entity menu](/programs/work-entities/assets/click_on_work_entity_menu.png)
2. Click on "Stakeholders".
    ![Click on Stakeholders](/programs/work-entities/assets/stakeholders-in-work-entity/click_on_stakeholder.png)
3. Click on the plus icon for opening the submenu. Then click on "Create new representative stakeholder".
    ![Click on the plus icon](/programs/work-entities/assets/stakeholders-in-work-entity/click_on_create_representative_stakeholder.png)

# What is the depth?

The depth is a tricky concept inside the MAATool. It defines the different levels of work entities inside a program.

Work entities are contained by a program, and work entities can contain other work entities. This nesting of work entities is what we call the depth.

![Work entities contained by a program](/programs/work-entities/assets/work_entities_contained_by_program.png)

This depth can be defined at the program level and in the work entity level. The depth of a program defines the maximum depth of the work entities that can be created inside the program. The depth of a work entity defines the maximum depth of the work entities that can be created inside that work entity.

![Depth](/programs/work-entities/assets/depth_configuration.png)

## How to configure the depth of a program?

To configure the depth of a program, follow these steps:

1. In the program details page, click on the left bottom corner where it says "Management".
    ![Click on Management](/programs/work-entities/assets/set-depth-in-program/click_on_program_management.png)
2. In the management page, click on the "Work Entity Types" tab.
    ![Click on Work entity type](/programs/work-entities/assets/set-depth-in-program/click_on_work_entity_types_config.png)
3. Set the name of the work entity type, the depth will be automatically set to the next number available. This name must be written in plural. Then click on "Create".
    ![Set the work entity type](/programs/work-entities/assets/set-depth-in-program/create_new_work_entity_type.png)
4. Refresh the page ([¿How to refresh the page?](https://www.wikihow.com/Refresh-a-Page)) and you will see the new work entity type created.
    ![New work entity type](/programs/work-entities/assets/set-depth-in-program/work_entity_type_created.png)

## How to configure the depth of a work entity?

To configure the depth of a work entity, follow these steps:

1. Open the work entity menu, that is in the left side of the sidebar work entity name.
    ![Open the work entity menu](/programs/work-entities/assets/click_on_work_entity_menu.png)
2. Click on the "Configuration" option.
    ![Click on Configuration](/programs/work-entities/assets/set-depth-in-work-entity/click_on_work_entity_configuration.png)
3. Set the name of the work entity type, the depth will be automatically set to the next number available. This name must be written in plural. Then click on "Create".
    - **CAUTION**: The first work entity type must be the same as the program work entity type if you don't want to rename it. The next work entity types can be different.
    ![Set the work entity type](/programs/work-entities/assets/set-depth-in-work-entity/set_own_work_entity_type_group_in_work_entity.png)
4. Refresh the page ([¿How to refresh the page?](https://www.wikihow.com/Refresh-a-Page)) and you will see the new work entity type created.
    ![New work entity type](/programs/work-entities/assets/set-depth-in-work-entity/sub_work_entity_type_created.png)