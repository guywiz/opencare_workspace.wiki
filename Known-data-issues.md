Some comments have a clash between `parent_comment_id` and `post_id`, in the sense that the parent comment is not part of the thread of the post. This is clearly impossible. Drupal solves the conflict by prioritising the post over the parent comment. Visual inspection confirms this is the right solution: the conflicted comments do make sense in the context of those threads. We stick to this rule. 

Comment structure:

    {
    nodes: [
    {
    node: {
    label: "<copied_from_title>", 
    title: "the_title>",
    content: " "<the_content>",
    comment_id: "25148",
    post_id: "6225",
    user_id: "32",
    user_name: "Noemi",
    parent_comment_id: "25143",
    creation_date: "Monday, October 24, 2016 - 12:56",
    group_id: "0"
    }
    },
    ...
    ]
    }

