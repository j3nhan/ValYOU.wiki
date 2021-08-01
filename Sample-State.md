{
    entities: {
        users: {
            1: {
                id: 1,
                first_name: "Michael Scott",
                email: "mscott@dundermifflin.com",
            },
            2: {
                id: 2,
                first_name: "Dwight Schrute",
                email: "dschrute@dundermifflin.com",
            },
            3: {
                id: 3,
                first_name: "Angela Martin",
                email: "amartin@dundermifflin.com"
            }
        },

        categories: {
            11: {
                id: 11, 
                category_name: "Minority-Owned",
            },
            12: {
                id: 12, 
                category_name: "Farmers Market",
            },
            13: {
                id: 13, 
                category_name: "Women-Owned",
            }, 
            14: {
                id: 14, 
                category_name: "Veteran-Owned",
            },
            15: {
                id: 15,
                category_name: "Disability-Owned"
            }
        },

        items: {
            21: {
                id: 21,
                item_name: "World's Best Boss Mug",
                seller_name: "Maya Bello",
                description: "Mug made with love and care",
                price: 15.00,
                category_id: 11,
            },
            22: {
                id: 22,
                item_name: "Fresh Beets",
                seller_name: "Gordan Greens",
                description: "Only the freshest and juicest beets are sold",
                price: 5.00,
                category_id: 12,
            },
            23: {
                id: 23,
                item_name: "Jacket for Cats",
                seller_name: "Julia Lopez",
                description: "Jacket made with 100% cotton",
                price: 30.00,
                category_id: 13
            }
        },

        cart_items: {
            31: {
                id: 31, 
                quantity: 2,
                user_id: 1,
                item_id: [21, 22],
            },
            32: {
                id: 32, 
                quantity: 5,
                user_id: 2,
                item_id: [22, 22, 22, 22, 22],
            },
            33: {
                id: 33, 
                quantity: 1,
                user_id: 3,
                item_id: 1
            }
        },

        reviews: {
            41: {
                id: 41, 
                rating: 5,
                title: "Great mug!",
                body: "My coffee tastes better when I use this mug!"
                author_id: 1,
                item_id: 21,
            },
            42: {
                id: 42, 
                rating: 4.5,
                title: "Could be better",
                body: "The beets were pretty good but they don't taste like the ones back home."
                author_id: 2,
                item_id: 22,
            },
            43: {
                rating: 3,
                title: "Cute but too warm",
                body: "My cat prefers not to wear it. Don't know if I would buy again."
                author_id: 3,
                item_id: 23
            }
        }
    },

    ui: {
        loading: true / false
    },

    errors: {
        login: ["Email and password combination cannot be found."],
        email: ["Email has already been taken."],
        password: ["Password must include a minimum of 6 characters."],
        review: ["Review must include rating."],
        checkout: ["Login is required for check out."]
    },

    session: { currentUserId: 1}
}
