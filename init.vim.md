" 自动保存
autocmd TextChanged,TextChangedI *.* silent write
" leader map
let mapleader=" "
" terminal size
let g:terminal_scrollback_buffer_size = 100000

" --- 基础设置
set nocompatible                                " 关闭兼容模式
set encoding=utf-8                              " 设置编码为utf-8

" --- 语法部分
syntax on                                       " 打开语法高亮
set showmatch                                   " 显示匹配的括号
set hlsearch

filetype plugin indent on " enable file type detection

" set cursor shape
let &t_SI = "\e[6 q"
let &t_EI = "\e[2 q"

" --- 编辑设置
set autoindent                                  " 自动缩进
set nu                                          " 行数
set rnu                                         " 相对行数
set incsearch                                   " 增量查找
set lbr                                         " 选择在合适的位置折行
set scrolloff=10                                " 滚动时保持上下五行
set nojoinspaces                                " 在两个单词之间不能输入两个空格
set backspace=indent,eol,start                  " backspace可用
" set mouse+=a                                    " 支持鼠标
set mouse=

" tab转换为4个空格
set expandtab
set tabstop=4
set shiftwidth=4
set softtabstop=4
" 智能搜索
set ignorecase
set smartcase
" tab自动补全
set wildmode=longest,list
set wildmenu
" 一些不太懂的配置
set timeout timeoutlen=1000 ttimeoutlen=100 " fix slow O inserts
set lazyredraw " skip redrawing screen in some cases
set history=8192 " more history
set laststatus=2
set hidden

" --- 按键映射
nmap Q <Nop>

" Ctrl C 复制
vnoremap <C-c> "*y
" Ctrl A 全选
nnoremap <C-a> ggVG

" Ctrl Enter 添加分号
nnoremap <NL> A;<Esc>
inoremap <NL> <Esc>A;<Esc>

" 粘贴时不会覆写注册器
xnoremap p pgvy

" buffer切换
nnoremap <C-]> <C-^>
" close a buffer
map <leader>q :bp<bar>sp<bar>bn<bar>bd<CR>
map <leader>Q :%bd\|e#<CR>

" 窗口操作
nnoremap <C-h> <C-w>h
nnoremap <C-j> <C-w>j
nnoremap <C-k> <C-w>k
nnoremap <C-l> <C-w>l
nnoremap <C-c> <C-w>c
tnoremap <C-h> <C-\><C-N><C-w>h
tnoremap <C-j> <C-\><C-N><C-w>j
tnoremap <C-k> <C-\><C-N><C-w>k
tnoremap <C-l> <C-\><C-N><C-w>l
inoremap <C-h> <C-\><C-N><C-w>h
inoremap <C-j> <C-\><C-N><C-w>j
inoremap <C-k> <C-\><C-N><C-w>k
inoremap <C-l> <C-\><C-N><C-w>l

" terminal
tnoremap <Esc><Esc> <C-\><C-n>
nnoremap <leader>t <cmd>vsplit term://bash<cr>

" Esc to set no highlight
nnoremap <Esc> :nohlsearch<CR><Esc>

" 设置vim使用系统剪贴板
set clipboard=unnamed

" --- 支持本地配置
let $LOCALFILE=expand("~/.vimrc_local")
if filereadable($LOCALFILE)
    source $LOCALFILE
endif

call plug#begin()
Plug 'preservim/nerdtree'
Plug 'nvim-treesitter/nvim-treesitter', {'do': ':TSUpdate'}
Plug 'nvim-treesitter/playground'
Plug 'nvim-lua/plenary.nvim'
Plug 'nvim-telescope/telescope.nvim', { 'tag': '0.1.1' }
Plug 'itchyny/lightline.vim'
Plug 'ellisonleao/gruvbox.nvim'
Plug 'airblade/vim-gitgutter'
Plug 'easymotion/vim-easymotion'
Plug 'tyru/open-browser.vim'
Plug 'aklt/plantuml-syntax'
Plug 'weirongxu/plantuml-previewer.vim'
call plug#end()

nnoremap <C-p> :NERDTreeToggle<CR>
nnoremap <C-f> :NERDTreeFind<CR>

nnoremap <leader>f <cmd>Telescope find_files<cr>
" nnoremap <leader>g <cmd>Telescope live_grep<cr>
nnoremap <leader>w :execute 'Telescope live_grep default_text=' . expand('<cword>')<cr>
nnoremap <leader>d <cmd>Telescope buffers<cr>
nnoremap <leader>h <cmd>Telescope help_tags<cr>


set foldmethod=expr
set foldexpr=nvim_treesitter#foldexpr()
set nofoldenable

lua << EOF
require"nvim-treesitter.install".prefer_git = true
require'nvim-treesitter.configs'.setup {
    -- A list of parser names, or "all" (the five listed parsers should always be installed)
    ensure_installed = { "c", "lua", "vim", "vimdoc", "query" },

    -- Install parsers synchronously (only applied to `ensure_installed`)
    sync_install = false,

    -- Automatically install missing parsers when entering buffer
    -- Recommendation: set to false if you don't have `tree-sitter` CLI installed locally
    auto_install = true,
    highlight = { enable = true, },
}
require'nvim-treesitter.configs'.setup {
    indent = {
        enable = true
    }
}
require('telescope').setup({
  defaults = {
    layout_config = {
      vertical = {
        prompt_position = "top",
        mirror = true,
      }
    },
  },
})
EOF

colorscheme gruvbox
" map  <Leader>w <Plug>(easymotion-bd-w)
" nmap <Leader>w <Plug>(easymotion-overwin-w)

nmap ( <Plug>(GitGutterPrevHunk)
nmap ) <Plug>(GitGutterNextHunk)
nmap <Leader>u <Plug>(GitGutterUndoHunk)
nmap <Leader>p <Plug>(GitGutterPreviewHunk)