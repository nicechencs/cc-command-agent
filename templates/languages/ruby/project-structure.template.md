# Ruby项目结构模板

## 项目架构

### Ruby on Rails标准项目结构
```
project-name/
├── app/                          # 应用程序代码
│   ├── controllers/              # 控制器
│   │   ├── application_controller.rb
│   │   ├── api/                  # API控制器
│   │   │   ├── base_controller.rb
│   │   │   ├── v1/
│   │   │   │   ├── users_controller.rb
│   │   │   │   └── auth_controller.rb
│   │   └── concerns/             # 控制器关注点
│   │       └── error_handler.rb
│   ├── models/                   # 模型
│   │   ├── application_record.rb
│   │   ├── user.rb
│   │   ├── concerns/             # 模型关注点
│   │   │   ├── authenticatable.rb
│   │   │   └── timestampable.rb
│   ├── serializers/              # API序列化器
│   │   ├── base_serializer.rb
│   │   └── user_serializer.rb
│   ├── services/                 # 业务逻辑服务
│   │   ├── base_service.rb
│   │   ├── user_service.rb
│   │   └── auth_service.rb
│   ├── jobs/                     # 后台作业
│   │   ├── application_job.rb
│   │   └── email_job.rb
│   ├── mailers/                  # 邮件处理
│   │   ├── application_mailer.rb
│   │   └── user_mailer.rb
│   ├── validators/               # 自定义验证器
│   │   └── email_validator.rb
│   ├── decorators/               # 装饰器模式
│   │   └── user_decorator.rb
│   ├── policies/                 # 授权策略
│   │   ├── application_policy.rb
│   │   └── user_policy.rb
│   └── views/                    # 视图文件
│       ├── layouts/
│       └── users/
├── config/                       # 配置文件
│   ├── application.rb            # 应用程序配置
│   ├── routes.rb                 # 路由配置
│   ├── database.yml              # 数据库配置
│   ├── environments/             # 环境配置
│   │   ├── development.rb
│   │   ├── test.rb
│   │   └── production.rb
│   ├── initializers/             # 初始化器
│   │   ├── cors.rb
│   │   ├── jwt.rb
│   │   └── sidekiq.rb
│   └── locales/                  # 国际化文件
│       ├── en.yml
│       └── zh-CN.yml
├── db/                           # 数据库相关
│   ├── migrate/                  # 数据库迁移
│   │   └── 001_create_users.rb
│   ├── seeds.rb                  # 数据填充
│   └── schema.rb                 # 数据库模式
├── lib/                          # 库文件
│   ├── tasks/                    # Rake任务
│   │   └── custom.rake
│   └── modules/                  # 自定义模块
│       └── api_helpers.rb
├── spec/                         # RSpec测试
│   ├── controllers/              # 控制器测试
│   ├── models/                   # 模型测试
│   ├── services/                 # 服务测试
│   ├── requests/                 # 请求测试
│   ├── factories/                # 工厂文件
│   │   └── users.rb
│   ├── support/                  # 测试支持文件
│   │   ├── database_cleaner.rb
│   │   └── factory_bot.rb
│   ├── rails_helper.rb
│   └── spec_helper.rb
├── storage/                      # 存储目录
├── tmp/                          # 临时文件
├── vendor/                       # 第三方代码
├── public/                       # 公共资源
│   ├── assets/
│   └── images/
├── .env.example                  # 环境变量示例
├── .gitignore                    # Git忽略文件
├── .rspec                        # RSpec配置
├── .rubocop.yml                  # RuboCop配置
├── Gemfile                       # Gem依赖
├── Gemfile.lock                  # 依赖锁定文件
├── Rakefile                      # Rake配置
├── config.ru                     # Rack配置
├── README.md                     # 项目说明
└── Dockerfile                    # Docker配置
```

## Gem配置

### Gemfile
```ruby
source 'https://rubygems.org'
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

ruby '3.2.0'

# 核心框架
gem 'rails', '~> 7.0.0'

# 数据库
gem 'pg', '~> 1.1'
gem 'sqlite3', '~> 1.4'

# Web服务器
gem 'puma', '~> 5.0'

# 资源处理
gem 'sass-rails', '>= 6'
gem 'webpacker', '~> 5.0'
gem 'turbo-rails'
gem 'stimulus-rails'

# JSON处理
gem 'jbuilder', '~> 2.7'

# 认证和授权
gem 'devise'
gem 'jwt'
gem 'pundit'

# API相关
gem 'rack-cors'
gem 'active_model_serializers'

# 后台作业
gem 'sidekiq'
gem 'redis', '~> 4.0'

# 工具库
gem 'bootsnap', '>= 1.4.4', require: false
gem 'image_processing', '~> 1.2'

# 环境变量
gem 'dotenv-rails'

# 性能监控
gem 'newrelic_rpm'

group :development, :test do
  gem 'byebug', platforms: [:mri, :mingw, :x64_mingw]
  gem 'rspec-rails'
  gem 'factory_bot_rails'
  gem 'faker'
  gem 'database_cleaner-active_record'
  gem 'shoulda-matchers'
  gem 'simplecov', require: false
end

group :development do
  gem 'web-console', '>= 4.1.0'
  gem 'listen', '~> 3.3'
  gem 'spring'
  gem 'rubocop', require: false
  gem 'rubocop-rails', require: false
  gem 'rubocop-rspec', require: false
  gem 'brakeman'
  gem 'bundler-audit'
end

group :test do
  gem 'capybara', '>= 3.26'
  gem 'selenium-webdriver'
  gem 'webdrivers'
  gem 'vcr'
  gem 'webmock'
end
```

## 编码规范

### 命名约定
- **类名**: PascalCase (UserService, AuthController)
- **方法和变量**: snake_case (get_user_by_id, user_name)
- **常量**: SCREAMING_SNAKE_CASE (MAX_RETRY_COUNT, API_BASE_URL)
- **文件名**: snake_case (user_service.rb, auth_controller.rb)

### 模型示例
```ruby
# app/models/user.rb
class User < ApplicationRecord
  include Authenticatable
  include Timestampable

  # 关联
  has_one :profile, dependent: :destroy
  has_many :posts, dependent: :destroy
  has_many :comments, dependent: :destroy

  # 验证
  validates :email, presence: true, uniqueness: true, format: { with: URI::MailTo::EMAIL_REGEXP }
  validates :username, presence: true, uniqueness: true, length: { minimum: 3, maximum: 50 }
  validates :password, length: { minimum: 8 }, if: :password_required?

  # 回调
  before_save :downcase_email
  before_create :generate_api_key
  after_create :send_welcome_email

  # 作用域
  scope :active, -> { where(active: true) }
  scope :verified, -> { where.not(email_verified_at: nil) }
  scope :recent, -> { order(created_at: :desc) }

  # 枚举
  enum role: { user: 0, admin: 1, moderator: 2 }
  enum status: { pending: 0, active: 1, suspended: 2 }

  # 方法
  def full_name
    "#{first_name} #{last_name}".strip
  end

  def verified?
    email_verified_at.present?
  end

  def can_edit?(resource)
    admin? || resource.user == self
  end

  def generate_jwt_token
    JWT.encode(
      {
        user_id: id,
        email: email,
        exp: 24.hours.from_now.to_i
      },
      Rails.application.secrets.secret_key_base
    )
  end

  private

  def downcase_email
    self.email = email.downcase if email.present?
  end

  def generate_api_key
    self.api_key = SecureRandom.hex(32)
  end

  def send_welcome_email
    UserMailer.welcome_email(self).deliver_later
  end

  def password_required?
    new_record? || password.present?
  end
end
```

### 服务层示例
```ruby
# app/services/user_service.rb
class UserService < BaseService
  def initialize(user_repository = nil)
    @user_repository = user_repository || User
  end

  def create_user(params)
    result = ServiceResult.new

    begin
      ActiveRecord::Base.transaction do
        user = @user_repository.new(user_params(params))
        
        if user.save
          create_user_profile(user, params[:profile_attributes]) if params[:profile_attributes]
          send_verification_email(user)
          
          result.success(user)
        else
          result.failure(user.errors.full_messages)
        end
      end
    rescue StandardError => e
      Rails.logger.error "Failed to create user: #{e.message}"
      result.failure(['Failed to create user'])
    end

    result
  end

  def update_user(user, params)
    result = ServiceResult.new

    begin
      if user.update(user_params(params))
        result.success(user)
      else
        result.failure(user.errors.full_messages)
      end
    rescue StandardError => e
      Rails.logger.error "Failed to update user #{user.id}: #{e.message}"
      result.failure(['Failed to update user'])
    end

    result
  end

  def deactivate_user(user)
    result = ServiceResult.new

    begin
      ActiveRecord::Base.transaction do
        user.update!(active: false, deactivated_at: Time.current)
        cancel_user_subscriptions(user)
        
        result.success(user)
      end
    rescue StandardError => e
      Rails.logger.error "Failed to deactivate user #{user.id}: #{e.message}"
      result.failure(['Failed to deactivate user'])
    end

    result
  end

  def authenticate_user(email, password)
    user = @user_repository.find_by(email: email.downcase)
    
    if user&.authenticate(password) && user.active?
      ServiceResult.new.success(user)
    else
      ServiceResult.new.failure(['Invalid credentials'])
    end
  end

  private

  def user_params(params)
    params.permit(:email, :username, :first_name, :last_name, :password, :password_confirmation)
  end

  def create_user_profile(user, profile_params)
    user.create_profile!(profile_params)
  end

  def send_verification_email(user)
    UserMailer.verification_email(user).deliver_later
  end

  def cancel_user_subscriptions(user)
    user.subscriptions.active.each(&:cancel!)
  end
end

# app/services/base_service.rb
class BaseService
  class ServiceResult
    attr_reader :data, :errors, :success

    def initialize
      @success = false
      @data = nil
      @errors = []
    end

    def success(data = nil)
      @success = true
      @data = data
      self
    end

    def failure(errors)
      @success = false
      @errors = Array(errors)
      self
    end

    def success?
      @success
    end

    def failure?
      !@success
    end
  end
end
```

### 控制器示例
```ruby
# app/controllers/api/v1/users_controller.rb
module Api
  module V1
    class UsersController < Api::BaseController
      before_action :authenticate_user!
      before_action :set_user, only: [:show, :update, :destroy]

      # GET /api/v1/users
      def index
        @users = User.includes(:profile)
                    .page(params[:page])
                    .per(params[:per_page] || 20)

        render json: @users, each_serializer: UserSerializer
      end

      # GET /api/v1/users/:id
      def show
        render json: @user, serializer: UserSerializer
      end

      # POST /api/v1/users
      def create
        result = UserService.new.create_user(user_params)

        if result.success?
          render json: result.data, serializer: UserSerializer, status: :created
        else
          render json: { errors: result.errors }, status: :unprocessable_entity
        end
      end

      # PATCH/PUT /api/v1/users/:id
      def update
        authorize @user

        result = UserService.new.update_user(@user, user_params)

        if result.success?
          render json: result.data, serializer: UserSerializer
        else
          render json: { errors: result.errors }, status: :unprocessable_entity
        end
      end

      # DELETE /api/v1/users/:id
      def destroy
        authorize @user

        result = UserService.new.deactivate_user(@user)

        if result.success?
          head :no_content
        else
          render json: { errors: result.errors }, status: :unprocessable_entity
        end
      end

      private

      def set_user
        @user = User.find(params[:id])
      rescue ActiveRecord::RecordNotFound
        render json: { error: 'User not found' }, status: :not_found
      end

      def user_params
        params.require(:user).permit(:email, :username, :first_name, :last_name, :password, :password_confirmation)
      end
    end
  end
end
```

## 测试策略

### RSpec配置
```ruby
# spec/rails_helper.rb
require 'spec_helper'
require File.expand_path('../config/environment', __dir__)
require 'rspec/rails'
require 'database_cleaner/active_record'
require 'simplecov'

# 代码覆盖率
SimpleCov.start 'rails' do
  add_filter '/spec/'
  add_filter '/config/'
  add_filter '/vendor/'
  
  minimum_coverage 80
end

RSpec.configure do |config|
  config.fixture_path = "#{::Rails.root}/spec/fixtures"
  config.use_transactional_fixtures = false
  config.infer_spec_type_from_file_location!
  config.filter_rails_from_backtrace!

  # FactoryBot
  config.include FactoryBot::Syntax::Methods

  # DatabaseCleaner
  config.before(:suite) do
    DatabaseCleaner.strategy = :transaction
    DatabaseCleaner.clean_with(:truncation)
  end

  config.around(:each) do |example|
    DatabaseCleaner.cleaning do
      example.run
    end
  end

  # Devise测试帮助方法
  config.include Devise::Test::ControllerHelpers, type: :controller
  config.include Devise::Test::IntegrationHelpers, type: :request
end

# Shoulda Matchers配置
Shoulda::Matchers.configure do |config|
  config.integrate do |with|
    with.test_framework :rspec
    with.library :rails
  end
end
```

### 模型测试示例
```ruby
# spec/models/user_spec.rb
require 'rails_helper'

RSpec.describe User, type: :model do
  subject { build(:user) }

  describe 'associations' do
    it { should have_one(:profile).dependent(:destroy) }
    it { should have_many(:posts).dependent(:destroy) }
    it { should have_many(:comments).dependent(:destroy) }
  end

  describe 'validations' do
    it { should validate_presence_of(:email) }
    it { should validate_uniqueness_of(:email) }
    it { should validate_presence_of(:username) }
    it { should validate_uniqueness_of(:username) }
    it { should validate_length_of(:username).is_at_least(3).is_at_most(50) }
    it { should validate_length_of(:password).is_at_least(8) }
  end

  describe 'enums' do
    it { should define_enum_for(:role).with_values(user: 0, admin: 1, moderator: 2) }
    it { should define_enum_for(:status).with_values(pending: 0, active: 1, suspended: 2) }
  end

  describe 'scopes' do
    let!(:active_user) { create(:user, active: true) }
    let!(:inactive_user) { create(:user, active: false) }
    let!(:verified_user) { create(:user, email_verified_at: Time.current) }

    it 'returns active users' do
      expect(User.active).to include(active_user)
      expect(User.active).not_to include(inactive_user)
    end

    it 'returns verified users' do
      expect(User.verified).to include(verified_user)
    end
  end

  describe '#full_name' do
    it 'returns the full name' do
      user = build(:user, first_name: 'John', last_name: 'Doe')
      expect(user.full_name).to eq('John Doe')
    end

    it 'handles nil names' do
      user = build(:user, first_name: nil, last_name: 'Doe')
      expect(user.full_name).to eq('Doe')
    end
  end

  describe '#verified?' do
    it 'returns true if email is verified' do
      user = build(:user, email_verified_at: Time.current)
      expect(user.verified?).to be true
    end

    it 'returns false if email is not verified' do
      user = build(:user, email_verified_at: nil)
      expect(user.verified?).to be false
    end
  end

  describe 'callbacks' do
    it 'downcases email before save' do
      user = create(:user, email: 'TEST@EXAMPLE.COM')
      expect(user.email).to eq('test@example.com')
    end

    it 'generates API key before create' do
      user = create(:user)
      expect(user.api_key).to be_present
      expect(user.api_key.length).to eq(64)
    end
  end
end
```

### 控制器测试示例
```ruby
# spec/controllers/api/v1/users_controller_spec.rb
require 'rails_helper'

RSpec.describe Api::V1::UsersController, type: :controller do
  let(:user) { create(:user) }
  let(:admin) { create(:user, role: :admin) }

  before { sign_in user }

  describe 'GET #index' do
    let!(:users) { create_list(:user, 3) }

    it 'returns a successful response' do
      get :index
      expect(response).to be_successful
    end

    it 'returns all users' do
      get :index
      expect(JSON.parse(response.body).size).to eq(4) # 3 created + 1 signed in user
    end
  end

  describe 'GET #show' do
    context 'with valid id' do
      it 'returns the user' do
        get :show, params: { id: user.id }
        expect(response).to be_successful
        expect(JSON.parse(response.body)['id']).to eq(user.id)
      end
    end

    context 'with invalid id' do
      it 'returns not found' do
        get :show, params: { id: 99999 }
        expect(response).to have_http_status(:not_found)
      end
    end
  end

  describe 'POST #create' do
    let(:valid_params) do
      {
        user: {
          email: 'new@example.com',
          username: 'newuser',
          password: 'password123',
          password_confirmation: 'password123'
        }
      }
    end

    context 'with valid parameters' do
      it 'creates a new user' do
        expect {
          post :create, params: valid_params
        }.to change(User, :count).by(1)
      end

      it 'returns created status' do
        post :create, params: valid_params
        expect(response).to have_http_status(:created)
      end
    end

    context 'with invalid parameters' do
      it 'returns validation errors' do
        post :create, params: { user: { email: 'invalid' } }
        expect(response).to have_http_status(:unprocessable_entity)
        expect(JSON.parse(response.body)).to have_key('errors')
      end
    end
  end
end
```

## 部署配置

### Dockerfile
```dockerfile
FROM ruby:3.2.0

# 安装系统依赖
RUN apt-get update -qq && apt-get install -y \
    build-essential \
    libpq-dev \
    nodejs \
    npm \
    && rm -rf /var/lib/apt/lists/*

# 安装Yarn
RUN npm install -g yarn

# 设置工作目录
WORKDIR /app

# 复制Gemfile
COPY Gemfile Gemfile.lock ./

# 安装gems
RUN gem install bundler && bundle install --jobs 4 --retry 3

# 复制package.json
COPY package.json yarn.lock ./

# 安装npm包
RUN yarn install --frozen-lockfile

# 复制应用代码
COPY . .

# 预编译资源
RUN RAILS_ENV=production bundle exec rails assets:precompile

# 暴露端口
EXPOSE 3000

# 启动命令
CMD ["bundle", "exec", "rails", "server", "-b", "0.0.0.0"]
```

### 环境配置 (.env.example)
```env
# Rails配置
RAILS_ENV=production
RAILS_SERVE_STATIC_FILES=true
RAILS_LOG_TO_STDOUT=true

# 数据库
DATABASE_URL=postgresql://username:password@localhost/database_name

# Redis
REDIS_URL=redis://localhost:6379/0

# 密钥
SECRET_KEY_BASE=your-secret-key-base
DEVISE_SECRET_KEY=your-devise-secret-key
JWT_SECRET=your-jwt-secret

# 邮件配置
SMTP_ADDRESS=smtp.gmail.com
SMTP_PORT=587
SMTP_DOMAIN=example.com
SMTP_USERNAME=your-email@gmail.com
SMTP_PASSWORD=your-app-password

# 第三方服务
AWS_ACCESS_KEY_ID=your-aws-access-key
AWS_SECRET_ACCESS_KEY=your-aws-secret-key
AWS_REGION=us-east-1
S3_BUCKET=your-s3-bucket

# 监控
NEW_RELIC_LICENSE_KEY=your-newrelic-license-key
```

## 性能最佳实践

### 数据库优化
```ruby
# 使用索引
class AddIndexToUsers < ActiveRecord::Migration[7.0]
  def change
    add_index :users, :email, unique: true
    add_index :users, [:active, :created_at]
  end
end

# 预加载关联
User.includes(:profile, :posts).where(active: true)

# 使用计数缓存
class Post < ApplicationRecord
  belongs_to :user, counter_cache: true
end
```

### 缓存策略
```ruby
# 片段缓存
<% cache @user do %>
  <%= render @user %>
<% end %>

# 查询缓存
Rails.cache.fetch("user_#{user.id}", expires_in: 1.hour) do
  expensive_calculation(user)
end

# 低级缓存
Rails.cache.write("key", "value", expires_in: 1.hour)
```

### 性能监控
```ruby
# config/application.rb
config.active_record.query_log_tags_enabled = true
config.log_level = :info

# 使用Bullet检测N+1查询
group :development do
  gem 'bullet'
end
```

---
*此模板适用于Ruby on Rails现代Web应用开发*