```python


# setup swagger-rest-tornado
class Application(tornado.web.Application):
    def __init__(self, **kwargs):
        setup_swagger(url_patterns,
                      swagger_url='/docs',
                      api_base_url='/',
                      description='',
                      api_version='1.0.0',
                      title='example title',
                      contact='username@example.com',
                      schemes=['https', 'http'],
                      security_definitions={
                          'ApiKeyAuth': {
                              'type': 'apiKey',
                              'in': 'header',
                              'name': 'X-API-Key'
                          }
                      })
        tornado.web.Application.__init__(self, url_patterns, **settings)
 
# register swagger scehma
@register_swagger_model
class PostModel:
    """
    ---
      type: object
      properties:
        id:
          type: integer
          format: int64
        post_id:
          type: integer
          format: int64
        body:
          type: string
          format: date-time
        status:
          type: string
          description: Order Status
          enum:
          - placed
          - approved
          - delivered
        complete:
          type: boolean
          default: false
    """

# example docstring
class PostsDetailsHandler(tornado.web.RequestHandler):
    def get(self, posts_id):
        """
        ---
        tags:
        - Posts
        summary: List posts
        description: List all posts in feed
        operationId: getPost
        responses:
           '200':
          description: successful operation
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/PostModel'
            '404':
              description: Not Found
              content: {}
        """
```
